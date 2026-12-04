---
{"dg-publish":true,"permalink":"/stick2-server/visao-geral-do-servidor/","title":{"pt":"🎯 Visão Geral do Servidor","en":"🎯 Server Overview"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🎯 Visão Geral do Servidor","en":"🎯 Server Overview"},"navOrder":1}}
---


:::lang pt

## 🖥️ O que é

O **Stick2Server** é o servidor de sincronização opcional do [[Stick2Planner/🎯 Visão Geral do Planner\|Stick2Planner]]. Ele é um serviço pequeno em **Dart/shelf + SQLite**, sem Flutter, feito para rodar em uma máquina própria — LAN, Tailscale/VPN ou proxy HTTPS.

- Repositório: [MikeMequis1/stick2server](https://github.com/MikeMequis1/stick2server)
- Versão de referência: **0.2.3**
- Compatibilidade: Stick2Planner **0.10.3**
- Imagens Docker: `ghcr.io/mikemequis1/stick2server:latest`
- Arquiteturas: `linux/amd64` e `linux/arm64`

## 🧠 O que ele armazena

O servidor guarda **payloads JSON opacos** por entidade, com revisão monotônica por item. Ele não interpreta tags, recorrência, cards de rotina ou lembretes.

Entidades:

| Entidade | Conteúdo |
| --- | --- |
| `postIt` | Tarefa, evento, pendência, Feito, recorrência, tags, horário |
| `note` | Nota atômica com Markdown ou linhas |
| `history` | Histórico append-only de post-its |
| `tag` | Definição de tag |
| `routine` | Rotina atômica: simples ou completa, com lembretes |
| `routineExecution` | Histórico imutável de execução |

## 🔄 Modelo de sincronização

```text
App ──POST /v1/sync──► Servidor
     ◄──acks, changes, conflicts──
```

- `baseRev` evita sobrescrever uma revisão que o dispositivo não viu.
- `changeId` torna o push idempotente.
- Um cursor global devolve apenas mudanças novas.
- Conflitos devolvem a versão atual do servidor para o app resolver.
- O pull pode ser paginado.

## 🧩 Compatibilidade

| Servidor | App |
| --- | --- |
| 0.2.2+ | Aceita `routine` |
| 0.2.3+ | Aceita `routineExecution` |
| < 0.2.2 | O app mantém rotinas na outbox |
| < 0.2.3 | O app mantém execuções na outbox |

O servidor também preserva cards completos já armazenados quando um cliente antigo envia uma atualização de rotina sem `mode`/`sections`.

## 🔐 Segurança em uma frase

Tokens de dispositivo são revogáveis e armazenados como SHA-256; o `ADMIN_TOKEN` é separado; a exposição esperada é LAN/Tailscale ou proxy HTTPS — **não** a internet aberta.

## 📚 Páginas

- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entidades]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sincronização & Conflitos]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]
- [[Stick2Server/❓ FAQ do Servidor\|❓ FAQ do Servidor]]

---

[[🗓️ Stick2Planner\|< Voltar ao Stick2Planner]]

:::

:::lang en

## 🖥️ What it is

**Stick2Server** is the optional synchronization server for [[Stick2Planner/🎯 Visão Geral do Planner\|Stick2Planner]]. It is a small **Dart/shelf + SQLite** service, without Flutter, meant to run on your own machine — LAN, Tailscale/VPN or an HTTPS proxy.

- Repository: [MikeMequis1/stick2server](https://github.com/MikeMequis1/stick2server)
- Reference version: **0.2.3**
- Compatibility: Stick2Planner **0.10.3**
- Docker image: `ghcr.io/mikemequis1/stick2server:latest`
- Architectures: `linux/amd64` and `linux/arm64`

## 🧠 What it stores

The server stores **opaque JSON payloads** per entity, with a monotonic revision per item. It does not interpret tags, recurrence, routine cards or reminders.

Entities:

| Entity | Content |
| --- | --- |
| `postIt` | Task, event, pending item, Feat, recurrence, tags, time |
| `note` | Atomic note with Markdown or lines |
| `history` | Append-only post-it history |
| `tag` | Tag definition |
| `routine` | Atomic routine: simple or complete, with reminders |
| `routineExecution` | Immutable execution history |

## 🔄 Sync model

```text
App ──POST /v1/sync──► Server
    ◄──acks, changes, conflicts──
```

- `baseRev` prevents overwriting a revision the device has not seen.
- `changeId` makes pushes idempotent.
- A global cursor returns only new changes.
- Conflicts return the current server version for the app to resolve.
- Pulls can be paginated.

## 🧩 Compatibility

| Server | App |
| --- | --- |
| 0.2.2+ | Accepts `routine` |
| 0.2.3+ | Accepts `routineExecution` |
| < 0.2.2 | The app keeps routines in the outbox |
| < 0.2.3 | The app keeps executions in the outbox |

The server also preserves stored complete cards when an old client sends a routine update without `mode`/`sections`.

## 🔐 Security in one sentence

Device tokens are revocable and stored as SHA-256; `ADMIN_TOKEN` is separate; the intended exposure is LAN/Tailscale or an HTTPS proxy — **not** the open internet.

## 📚 Pages

- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entities]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sync & Conflicts]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]
- [[Stick2Server/❓ FAQ do Servidor\|❓ Server FAQ]]

---

[[🗓️ Stick2Planner\|< Back to Stick2Planner]]

:::
