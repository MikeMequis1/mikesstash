---
{"dg-publish":true,"permalink":"/stick2-planner/","title":{"pt":"🗓️ Stick2Planner","en":"🗓️ Stick2Planner"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🗓️ Stick2Planner","en":"🗓️ Stick2Planner"},"navOrder":6}}
---

![stick2planner-demo-test-5s.gif](/img/user/img/stick2planner-demo-test-5s.gif)
# 🗓️ Stick2Planner

:::lang pt

**Stick2Planner** é um planner visual *offline-first* para Android, Windows e Linux. Agenda, tarefas, rotinas e notas Markdown ficam em um banco SQLite local; a sincronização com um servidor próprio é opcional.

O projeto nasceu de uma necessidade pessoal: reunir compromissos, tarefas soltas, pendências e notas em um só lugar, sem depender de conta, assinatura ou conexão permanente. A interface parte da metáfora de um mural de post-its — rápida de ler, fácil de reorganizar e inteiramente local.

[Repositório](https://github.com/MikeMequis1/Stick2Planner) · [Releases](https://github.com/MikeMequis1/Stick2Planner/releases) · [Stick2Server](https://github.com/MikeMequis1/stick2server)

*Última atualização: 19 de novembro de 2026*

:::

:::lang en

**Stick2Planner** is an offline-first visual planner for Android, Windows and Linux. Calendar, tasks, routines and Markdown notes live in a local SQLite database; synchronization with a self-hosted server is optional.

The project started from a personal need: keep appointments, loose tasks, pending items and notes in one place without requiring an account, subscription or permanent connection. The interface is built around the metaphor of a post-it board — quick to read, easy to rearrange and entirely local.

[Repository](https://github.com/MikeMequis1/Stick2Planner) · [Releases](https://github.com/MikeMequis1/Stick2Planner/releases) · [Stick2Server](https://github.com/MikeMequis1/stick2server)

*Last updated: November 19, 2026*

:::

[[Stick2Planner/🎯 Visão Geral do Planner\|🎯 Visão Geral]]
[[Stick2Planner/🧠 Arquitetura\|🧠 Arquitetura]]
[[Stick2Planner/✨ Funcionalidades\|✨ Funcionalidades]]
[[Stick2Planner/📱 Plataformas & Instalação\|📱 Plataformas & Instalação]]
[[Stick2Planner/🔄 Sincronização\|🔄 Sincronização]]
[[Stick2Planner/🧪 Testes & Validação\|🧪 Testes & Validação]]
[[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]
[[Stick2Planner/❓ FAQ\|❓ FAQ]]
[[Stick2Planner/⬇️ Releases\|⬇️ Releases]]
[[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Stick2Server]]

:::lang pt

## 📌 Em resumo

| Item | Estado |
| --- | --- |
| Versão atual | **0.10.3+21** |
| Esquema local | **SQLite v13** |
| Plataformas | Android 7.0+, Windows 10/11 x64, Linux x64 (GTK 3) |
| Sincronização | Opcional, com Stick2Server **0.2.3** |
| Testes automatizados | **364** na árvore atual |
| Conta/nuvem | Sem conta, sem nuvem obrigatória |

## 🧭 Comece por aqui

- **Quer entender o projeto?** [[Stick2Planner/🎯 Visão Geral do Planner\|🎯 Visão Geral]]
- **Quer instalar?** [[Stick2Planner/📱 Plataformas & Instalação\|📱 Plataformas & Instalação]]
- **Quer saber o que existe hoje?** [[Stick2Planner/✨ Funcionalidades\|✨ Funcionalidades]]
- **Quer sincronizar?** [[Stick2Planner/🔄 Sincronização\|🔄 Sincronização]] e [[Stick2Server/🎯 Visão Geral do Servidor\|Stick2Server]]
- **Quer saber o que falta?** [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]] e [[Stick2Planner/🧪 Testes & Validação\|🧪 Testes & Validação]]

## 🧩 O que torna o projeto diferente

- **Offline por padrão:** o app abre, edita, busca, faz backup e reorganiza tudo sem rede.
- **Servidor opcional:** o Stick2Server é auto-hospedado e nunca vira a fonte primária.
- **Um só modelo:** eventos, tarefas, pendências, rotinas e notas compartilham o mesmo banco e as mesmas regras.
- **Desktop sem fork:** Android, Windows e Linux usam o mesmo código Flutter, o mesmo domínio e o mesmo esquema.
- **Estados não apagam conteúdo:** concluir ou cancelar preserva o registro; exclusões usam tombstones.
- **Portabilidade real:** backup JSON versionado e sincronização por entidades, nunca por arquivo SQLite.

## 🔗 Documentação técnica

- [Arquitetura](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/ARCHITECTURE.md)
- [Desenvolvimento](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/DEVELOPMENT.md)
- [Sincronização](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/SYNC.md)
- [Qualidade e validação](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/QUALITY.md)

*Referências:*
- [Flutter](https://flutter.dev/)
- [Drift](https://drift.simonbinder.eu/)
- [SQLite](https://sqlite.org/)
- [Dart](https://dart.dev/)
- [shelf](https://pub.dev/packages/shelf)
- [Digital Garden](https://github.com/oleeskild/digitalgarden)

[[🏡 Home Page\|< Voltar]]

:::

:::lang en

## 📌 At a glance

| Item | State |
| --- | --- |
| Current version | **0.10.3+21** |
| Local schema | **SQLite v13** |
| Platforms | Android 7.0+, Windows 10/11 x64, Linux x64 (GTK 3) |
| Sync | Optional, with Stick2Server **0.2.3** |
| Automated tests | **364** in the current tree |
| Account/cloud | No account, no mandatory cloud |

## 🧭 Start here

- **Want the project story?** [[Stick2Planner/🎯 Visão Geral do Planner\|🎯 Overview]]
- **Want to install it?** [[Stick2Planner/📱 Plataformas & Instalação\|📱 Platforms & Installation]]
- **Want to see what exists today?** [[Stick2Planner/✨ Funcionalidades\|✨ Features]]
- **Want to sync?** [[Stick2Planner/🔄 Sincronização\|🔄 Synchronization]] and [[Stick2Server/🎯 Visão Geral do Servidor\|Stick2Server]]
- **Want to know what is missing?** [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]] and [[Stick2Planner/🧪 Testes & Validação\|🧪 Tests & Validation]]

## 🧩 What makes it different

- **Offline by default:** the app opens, edits, searches, backs up and rearranges everything without a network.
- **Optional server:** Stick2Server is self-hosted and never becomes the primary source.
- **One model:** events, tasks, pending items, routines and notes share the same database and rules.
- **Desktop without a fork:** Android, Windows and Linux use the same Flutter code, domain and schema.
- **States do not erase content:** completing or cancelling keeps the record; deletions use tombstones.
- **Real portability:** versioned JSON backup and entity-based sync, never direct SQLite-file sync.

## 🔗 Technical documentation

- [Architecture](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/ARCHITECTURE.md)
- [Development](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/DEVELOPMENT.md)
- [Synchronization](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/SYNC.md)
- [Quality and validation](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/QUALITY.md)

*References:*
- [Flutter](https://flutter.dev/)
- [Drift](https://drift.simonbinder.eu/)
- [SQLite](https://sqlite.org/)
- [Dart](https://dart.dev/)
- [shelf](https://pub.dev/packages/shelf)
- [Digital Garden](https://github.com/oleeskild/digitalgarden)

[[🏡 Home Page\|< Back]]

:::
