# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

WORKDIR /src

# Copy the complete repository
COPY . .

# Restore dependencies
RUN dotnet restore "src/OpenPayLab.Api/OpenPayLab.Api.csproj"

# Publish application
RUN dotnet publish "src/OpenPayLab.Api/OpenPayLab.Api.csproj" \
    --configuration Release \
    --output /app/publish \
    --no-restore

# Stage 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final

WORKDIR /app

COPY --from=build /app/publish .

# Configure HTTP port
ENV ASPNETCORE_HTTP_PORTS=8080

EXPOSE 8080

# Run as non-root user
USER $APP_UID

ENTRYPOINT ["dotnet", "OpenPayLab.Api.dll"]
