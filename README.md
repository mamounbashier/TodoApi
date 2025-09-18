# TodoApi (.NET 8 Minimal API)

A tiny CRUD API for todos using ASP.NET Core Minimal APIs with in-memory storage and Swagger.

## Run
```bash
dotnet restore
dotnet run
```

Open Swagger UI at `https://localhost:5001/swagger` (or the printed URL).

## Endpoints
- `GET /todos` – list all
- `GET /todos/{id}` – get one
- `POST /todos` – create
- `PUT /todos/{id}` – update
- `DELETE /todos/{id}` – delete
