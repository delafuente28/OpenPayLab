pipeline
{
    agent
    {
        label 'dotnet-10'
    }
    options
    {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }
    stages
    {
        stage('Checkout')
        {
            steps
            {
                checkout scm
            }
        }
        stage('Clean Previous Test Results')
        {
            steps
            {
                sh 'rm -rf TestResults'
            }
        }
        stage('Restore')
        {
            steps
            {
                sh 'dotnet restore OpenPayLab.slnx'
                sh 'dotnet tool restore'
            }
        }
        stage('SonarQube Begin Analysis')
        {
            steps
            {
                script
                {
                    env.SONAR_SCANNER_HOME = tool 'SonarScannerForDotNet'
                }

                withSonarQubeEnv('SonarQubeCloud')
                {
                    sh '''
                        dotnet "$SONAR_SCANNER_HOME/SonarScanner.MSBuild.dll" begin \
                            /k:"delafuente28_OpenPayLab" \
                            /o:"delafuente28" \
                            /d:sonar.token="$SONAR_AUTH_TOKEN" \
                            /d:sonar.cs.opencover.reportsPaths="TestResults/**/coverage.opencover.xml"
                    '''
                }
            }
        }
        stage('Build')
        {
            steps
            {
                sh 'dotnet build OpenPayLab.slnx --configuration Release --no-restore --no-incremental --disable-build-servers'
            }
        }
        stage('Tests')
        {
            steps
            {
                sh 'dotnet test OpenPayLab.slnx --configuration Release --no-build --no-restore --collect:"XPlat Code Coverage" --logger "trx;LogFileName=tests.trx" --results-directory TestResults -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=opencover,cobertura'
            }
        }
        stage('SonarQube End Analysis')
        {
            steps
            {
                withSonarQubeEnv('SonarQubeCloud')
                {
                    sh '''
                        dotnet "$SONAR_SCANNER_HOME/SonarScanner.MSBuild.dll" end \
                            /d:sonar.token="$SONAR_AUTH_TOKEN"
                    '''
                }
            }
        }
        stage('Quality Gate')
        {
            steps
            {
                sh 'bash scripts/check-coverage.sh'
            }
        }
        stage('Docker Build')
        {
            steps
            {
                sh 'docker build -f src/OpenPayLab.Api/Dockerfile -t openpaylab-api:ci-${BUILD_NUMBER} .'
                sh 'docker tag openpaylab-api:ci-${BUILD_NUMBER} openpaylab-api:ci'
            }
        }        
        stage('Local Deploy')
        {
            steps
            {
                sh '''
                    set -eu

                    NEW_IMAGE="openpaylab-api:ci-${BUILD_NUMBER}"
                    PREVIOUS_IMAGE_ID=""
                    EXPECTED_IMAGE_ID=$(docker image inspect --format '{{.Id}}' "$NEW_IMAGE")

                    # Preserve the currently deployed image
                    if docker inspect openpaylab-api >/dev/null 2>&1; then
                        PREVIOUS_IMAGE_ID=$(docker inspect --format '{{.Image}}' openpaylab-api)

                        docker tag "$PREVIOUS_IMAGE_ID" openpaylab-api:previous

                        SAVED_PREVIOUS_IMAGE_ID=$(docker image inspect --format '{{.Id}}' openpaylab-api:previous)

                        if [ "$SAVED_PREVIOUS_IMAGE_ID" != "$PREVIOUS_IMAGE_ID" ]; then
                            echo "ERROR: Previous image backup verification failed"
                            exit 1
                        fi

                        echo "Previous image preserved: $PREVIOUS_IMAGE_ID"

                        docker rm -f openpaylab-api
                    else
                        docker image rm openpaylab-api:previous >/dev/null 2>&1 || true
                        echo "No previous deployment found"
                    fi

                    # Verify that the expected container is running and responding
                    wait_for_api()
                    {
                        for attempt in $(seq 1 30); do
                            if docker inspect openpaylab-api >/dev/null 2>&1; then
                                RUNNING=$(docker inspect --format '{{.State.Running}}' openpaylab-api)
                                CONTAINER_IMAGE=$(docker inspect --format '{{.Image}}' openpaylab-api)

                                if [ "$RUNNING" = "true" ] && \
                                [ "$CONTAINER_IMAGE" = "$EXPECTED_IMAGE_ID" ] && \
                                curl -fsS http://host.docker.internal:8081/weatherforecast >/dev/null 2>&1; then
                                    return 0
                                fi
                            fi

                            echo "Waiting for API... attempt $attempt/30"
                            sleep 2
                        done

                        return 1
                    }

                    # Restore the previous deployment if the new one fails
                    rollback()
                    {
                        echo "ERROR: New deployment failed. Starting rollback..."

                        docker rm -f openpaylab-api >/dev/null 2>&1 || true

                        if [ -z "$PREVIOUS_IMAGE_ID" ]; then
                            echo "ERROR: No previous deployment available for rollback"
                            exit 1
                        fi

                        if ! docker image inspect "$PREVIOUS_IMAGE_ID" >/dev/null 2>&1; then
                            echo "ERROR: Previous image is no longer available"
                            exit 1
                        fi

                        EXPECTED_IMAGE_ID="$PREVIOUS_IMAGE_ID"

                        if ! docker run -d \
                            --name openpaylab-api \
                            --restart unless-stopped \
                            -p 127.0.0.1:8081:8080 \
                            "$PREVIOUS_IMAGE_ID"; then
                            echo "ERROR: Could not start previous deployment"
                            exit 1
                        fi

                        if wait_for_api; then
                            echo "Rollback successful. Previous deployment restored."
                        else
                            echo "ERROR: Previous deployment could not become healthy"
                            docker logs openpaylab-api || true
                            exit 1
                        fi

                        # The deployment failed, even though rollback succeeded
                        exit 1
                    }

                    # Deploy the new image
                    echo "Deploying $NEW_IMAGE"

                    if ! docker run -d \
                        --name openpaylab-api \
                        --restart unless-stopped \
                        -p 127.0.0.1:8081:8080 \
                        "$NEW_IMAGE"; then
                        rollback
                    fi

                    # Verify the new deployment
                    if wait_for_api; then
                        echo "New deployment is responding successfully"
                    else
                        echo "New deployment failed its readiness check"
                        docker logs openpaylab-api || true
                        rollback
                    fi

                    # Remove obsolete CI images, keeping current and previous deployments
                    CURRENT_IMAGE=$(docker image inspect --format '{{.Id}}' "$NEW_IMAGE")
                    PREVIOUS_IMAGE=$(docker image inspect --format '{{.Id}}' openpaylab-api:previous 2>/dev/null || true)

                    for image in $(docker images --format '{{.Repository}}:{{.Tag}}' | grep -E '^openpaylab-api:ci-[0-9]+$' || true); do
                        IMAGE_ID=$(docker image inspect --format '{{.Id}}' "$image")

                        if [ "$IMAGE_ID" != "$CURRENT_IMAGE" ] && \
                        { [ -z "$PREVIOUS_IMAGE" ] || [ "$IMAGE_ID" != "$PREVIOUS_IMAGE" ]; }; then
                            echo "Removing obsolete image tag: $image"
                            docker image rm "$image" || echo "WARNING: Could not remove $image"
                        fi
                    done

                    echo "Deployment completed successfully"
                '''
            }
        }
    }
    post
    {
        always
        {
            script
            {
                if (fileExists('TestResults/tests.trx'))
                {
                    sh 'dotnet trx2junit TestResults/tests.trx'

                    if (fileExists('TestResults/tests.xml'))
                    {
                        junit 'TestResults/tests.xml'
                    }
                }
            }

            archiveArtifacts artifacts: 'TestResults/**/coverage.cobertura.xml',
                 allowEmptyArchive: false
        }
    }
}
