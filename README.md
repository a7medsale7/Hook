# 🎣 HOOK: Sustainable Fishing Ecosystem Platform

Graduation project. A back-end platform built with **ASP.NET Core (.NET 9)** that serves a React web app and a Flutter mobile app.

## Features
- **Trip booking** and a **marketplace** for the fishing community
- **Community module** with vote-gated complaint escalation
- **FishGuard AI**: a RAG-based regulation assistant (vector search + LLM) for fishing rules, including Egypt's fishing ban seasons
- **Real-time notifications** with SignalR and Firebase Cloud Messaging
- **JWT authentication** with role-based access control (RBAC)

## Tech stack
![.NET](https://img.shields.io/badge/.NET_9-4F6D8A?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-4F6D8A?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-6B7F94?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![React](https://img.shields.io/badge/React-7A8FA6?style=flat-square&logo=react&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-7A8FA6?style=flat-square&logo=flutter&logoColor=white)

EF Core, MediatR (CQRS), JWT, SignalR, Serilog, xUnit and Moq (70%+ test coverage), Firebase Cloud Messaging.

## Architecture
Clean Architecture with four layers, in the solution folders:
- `CleanArchStarter.Domain`: entities and business rules
- `CleanArchStarter.Application`: use cases (CQRS with MediatR)
- `CleanArchStarter.Infrastructure`: EF Core, SQL Server, external services
- `CleanArchStarter.Api`: ASP.NET Core Web API

## Author
Ahmed Mostafa Saleh, back-end developer. [LinkedIn](https://www.linkedin.com/in/ahmed-saleh--)
