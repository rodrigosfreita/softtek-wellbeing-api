# Softtek Wellbeing API — IDEA-Ready (.NET 8 + MongoDB + JWT + Swagger)

Preparado para rodar via **IntelliJ IDEA** (com .NET CLI) ou **JetBrains Rider**.

## Rodar
1) Suba o MongoDB:
```bash
docker compose up -d
```
2) Execute a API:
```bash
dotnet restore
dotnet build
dotnet run --project src/SofttekWellbeing.API/SofttekWellbeing.API.csproj
```
Swagger: http://localhost:5199/swagger
