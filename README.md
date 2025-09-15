# Softtek Wellbeing Backend (.NET 8 + MongoDB)

Back-end para o Challenge Softtek (Sprint 2): APIs RESTful para avaliação de riscos psicossociais, check-in emocional, conteúdos de apoio e logs.
Inclui **JWT Auth**, **MongoDB**, **Swagger** e estrutura em camadas (Controllers, Services, Repositories).

## Como rodar
1) Suba o MongoDB local com Docker:
```bash
docker compose up -d
```
2) Configure as variáveis em `appsettings.Development.json` (ConnectionString/DatabaseName/Jwt).
3) Restaure e execute a API:
```bash
dotnet restore
dotnet build
dotnet run --project src/SofttekWellbeing.API/SofttekWellbeing.API.csproj
```
Acesse Swagger em: `http://localhost:5199/swagger` (porta definida no `launchSettings.json`).

## Estrutura
- `Controllers/` rotas REST
- `Services/` regras de negócio
- `Repositories/` persistência MongoDB
- `Models/` entidades e DTOs
- `Infrastructure/` configs de Mongo e JWT
- `Logging/` modelo de logs

## Endpoints principais
- Auth: `POST /api/auth/login`, `POST /api/auth/register`
- Avaliações: `POST /api/avaliacoes`, `GET /api/avaliacoes/{usuarioId}`
- Check-ins: `POST /api/checkins`, `GET /api/checkins/{usuarioId}`
- Apoio: `GET /api/apoio`
- Logs: `GET /api/logs` (apenas admin, exemplo)
