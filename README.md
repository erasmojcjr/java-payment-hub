# Java Payment Hub

> Projeto de portfólio para explorar uma plataforma de pagamentos modular e orientada a eventos.
> Portfolio project exploring a modular, event-driven payments platform.

## Objetivo | Purpose

Demonstrar arquitetura Java escalável, Domain-Driven Design (DDD), Clean Architecture,
microsserviços, mensageria e serviços AWS emulados localmente. Esta etapa contém somente
a configuração inicial do repositório; ainda não há serviços nem frontend.

Demonstrate scalable Java architecture, Domain-Driven Design (DDD), Clean Architecture,
microservices, messaging, and locally emulated AWS services. This stage contains only the
repository bootstrap; no services or frontend have been implemented yet.

## Ambiente | Environment

- Java 25 (LTS) e Maven
- Node.js 24 LTS e Git
- Docker e Docker Compose para desenvolvimento local

O ambiente de desenvolvimento é definido em `.devcontainer/devcontainer.json`.
The development environment is defined in `.devcontainer/devcontainer.json`.

## Princípios | Principles

- Código limpo, SOLID, DDD e Clean Architecture.
- Microsserviços e arquitetura orientada a eventos.
- Kafka e serviços AWS emulados localmente (Lambda, SNS e SQS).
- Angular, PostgreSQL e Docker Compose quando os componentes forem adicionados.
- Sem custo adicional e sem credenciais externas obrigatórias.
- Testes objetivos dos fluxos essenciais; evitar complexidade desnecessária.
- Planejamento e desenvolvimento guiados por BMAD, sem exigir sua instalação nesta etapa.
- Documentação em português e inglês.

## Início rápido | Quick start

Abra o repositório no Dev Container para obter Java, Maven, Node.js e Git. Docker Compose
será usado para infraestrutura local quando ela for definida. Nenhum recurso AWS real é
provisionado por este projeto.

Open the repository in the Dev Container for Java, Maven, Node.js, and Git. Docker Compose
will be used for local infrastructure when it is defined. This project provisions no real
AWS resources.
