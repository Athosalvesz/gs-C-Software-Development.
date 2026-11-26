# EcoAlerta Ipiranga — Backend Web API (.NET / C#)
**Disciplina:** C# Software Development (FIAP — Engenharia de Software)  
**Desafio:** CitizenTech — ODS 11 & ODS 13  

## Visão Geral
API REST em **C# / .NET** para gerenciar alertas climáticos e relatos sanitizados do **Ipiranga (São Paulo/SP)**, conectando dados de monitoramento aos clientes da aplicação.

## Requisitos Implementados
* **POO, Interfaces e DI:** `AlertaClimatico`, `IAlertaService`, `AlertaService` e injeção de dependência via `AddScoped`.
* **EF Core + LINQ:** `AppDbContext` com consultas assíncronas usando `Where`, `OrderByDescending` e `ToListAsync`.
* **Async/Await:** Fluxo assíncrono em serviços e controllers (`Task<T>`).
* **Swagger:** Documentação interativa disponível em `/swagger`.

## Como Executar
```bash
cd Downloads/gs\ c\#/EcoAlerta.Api
dotnet run