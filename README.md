# TaskManagementApi (.NET 10)

Projeto pronto em .NET 10 com:
- ASP.NET Core Web API
- SQLite
- JWT
- Swagger
- Cadastro/login
- CRUD de tarefas

## Como rodar
1. Abra o arquivo `TaskManagementApi.csproj` no Visual Studio.
2. Aguarde restaurar os pacotes.
3. Rode com `Ctrl + F5`.
4. Abra `/swagger`.

## Observação
O banco SQLite é criado automaticamente na primeira execução com `EnsureCreated()`.
Não precisa rodar migration.
