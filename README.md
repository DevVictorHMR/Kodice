# Kodice

Aplicação para celular e web (PWA) para criar, guardar e acessar fichas de personagens de RPG de mesa.
O primeiro sistema suportado é **Ordem Paranormal RPG**; a plataforma é desenhada para receber
outros sistemas (D&D 5e, O Chamado de Cthulhu etc.) como módulos plugáveis.

## Stack

| Camada | Tecnologia |
|---|---|
| App (cliente) | Expo + React Native (React Native Web), publicado como **PWA** |
| API | NestJS (Node.js + TypeScript) |
| Banco | SQL Server (container Docker) |
| Arquivos (galeria) | Armazenamento S3-compatível (MinIO em Docker no dev) |

## Documentação

| Documento | Conteúdo |
|---|---|
| [docs/01-visao-geral.md](docs/01-visao-geral.md) | Visão do produto, personas, escopo, glossário |
| [docs/02-arquitetura.md](docs/02-arquitetura.md) | Arquitetura, monorepo, modelo de dados e o contrato de sistemas plugáveis |
| [prototipo/index.html](prototipo/index.html) | Protótipo navegável, app e web (abre direto no navegador) |

## Como trabalhamos

Projeto pessoal, em fluxo livre: cada ideia é desenhada e refinada **primeiro no protótipo**;
só depois de aprovada no protótipo ela é implementada no app real (Expo + Nest).

## Temas por sistema

Cada sistema de RPG tem a sua identidade visual. Ordem Paranormal usa o tema **Ficha de Agente**
(pasta marrom do arquivo da Ordem, títulos datilografados, carimbos). Os próximos sistemas
(O Chamado de Cthulhu, D&D…) ganham temas próprios quando chegarem.
