---
{"dg-publish":true,"permalink":"/stick2-server/api-and-entidades/","title":{"pt":"🔌 API & Entidades","en":"🔌 API & Entities"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🔌 API & Entidades","en":"🔌 API & Entities"},"navOrder":3}}
---


:::lang pt

## 🌐 Endpoints

| Método | Rota | Auth | Uso |
| --- | --- | --- | --- |
| `GET` | `/v1/health` | — | Saúde, versão e `serverId` |
| `POST` | `/v1/pair` | Token de pareamento | Trocar por token de dispositivo |
| `POST` | `/v1/sync` | Token de dispositivo | Push + pull em uma chamada |
| `GET` | `/v1/sync/stats` | Token de dispositivo | Contagens de dados ativos |
| `GET` | `/v1/sync/snapshot` | Token de dispositivo | Snapshot remoto completo |
| `POST` | `/v1/sync/replace` | Token de dispositivo | Substituir o conjunto remoto |

Rotas administrativas (`/v1/admin/*` e APIs da página web) usam `ADMIN_TOKEN`, não o token do dispositivo.

## 🧩 Entidades

| Entidade | Papel |
| --- | --- |
| `postIt` | Post-it completo, com recorrência, tags, horário e lembrete |
| `note` | Nota atômica: Markdown ou linhas |
| `history` | Histórico append-only |
| `tag` | Definição de tag |
| `routine` | Rotina atômica, simples ou completa |
| `routineExecution` | Execução imutável, com `dedupeKey` |

Payloads são opacos. Adicionar campos no app não exige migração do servidor.

## 🔁 Semântica do sync

### Push

Cada mudança leva:

- `changeId`;
- `entity` e `entityId`;
- `baseRev`;
- `updatedAt`;
- `deleted`;
- `payload` canônico.

O servidor aceita se `baseRev` é a revisão atual. Caso contrário, devolve um conflito com a versão atual.

Reenviar o mesmo `changeId` devolve o ack anterior, sem duplicar.

### Pull

- `since` é o cursor.
- `limit` controla o lote.
- A resposta traz `changes`, `acks`, `conflicts`, `cursor` e `more`.

### Stats e snapshot

- `/v1/sync/stats` alimenta a revisão local × remoto.
- `/v1/sync/snapshot` é usado em **manter remoto**.
- `/v1/sync/replace` é usado em **manter local**; o que não existe no upload vira tombstone, e o histórico é preservado.

## 📦 Limites

- Corpo da requisição: até **8 MB**.
- Payload individual: até **1 MB**.
- Lote: até **500** mudanças.

## 🧱 Compatibilidade de payload

- Post-its antigos sem `timeMinutes`, `tagIds`, `recurrence` ou `occurrenceStatuses` usam padrões.
- `seriesId` representa segmentos da mesma série.
- Rotinas completas usam `mode: "complete"` e `sections` aninhadas.
- Servidores antigos não conhecem `routine`/`routineExecution`; o app segura essas entidades na outbox.

## 🔐 Autenticação

- Token de dispositivo no header `Authorization: Bearer <token>`.
- Tokens armazenados como SHA-256 e comparados em tempo constante.
- Pareamento por token de uso único, TTL de 5 min.
- Revogação retorna **401** no próximo sync.

## 📚 Relacionados

- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sincronização & Conflitos]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]]
- [README do Stick2Server](https://github.com/MikeMequis1/stick2server#readme)

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Voltar ao servidor]]

:::

:::lang en

## 🌐 Endpoints

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/v1/health` | — | Health, version and `serverId` |
| `POST` | `/v1/pair` | Pairing token | Exchange for a device token |
| `POST` | `/v1/sync` | Device token | Push + pull in one call |
| `GET` | `/v1/sync/stats` | Device token | Active data counts |
| `GET` | `/v1/sync/snapshot` | Device token | Full remote snapshot |
| `POST` | `/v1/sync/replace` | Device token | Replace the remote set |

Administrative routes (`/v1/admin/*` and web page APIs) use `ADMIN_TOKEN`, not the device token.

## 🧩 Entities

| Entity | Role |
| --- | --- |
| `postIt` | Full post-it, with recurrence, tags, time and reminder |
| `note` | Atomic note: Markdown or lines |
| `history` | Append-only history |
| `tag` | Tag definition |
| `routine` | Atomic routine, simple or complete |
| `routineExecution` | Immutable execution with `dedupeKey` |

Payloads are opaque. Adding app fields does not require a server migration.

## 🔁 Sync semantics

### Push

Each change carries:

- `changeId`;
- `entity` and `entityId`;
- `baseRev`;
- `updatedAt`;
- `deleted`;
- canonical `payload`.

The server accepts when `baseRev` is the current revision. Otherwise it returns a conflict with the current version.

Resending the same `changeId` returns the previous ack without duplicating.

### Pull

- `since` is the cursor.
- `limit` controls the batch.
- The response carries `changes`, `acks`, `conflicts`, `cursor` and `more`.

### Stats and snapshot

- `/v1/sync/stats` feeds the local vs remote review.
- `/v1/sync/snapshot` is used for **keep remote**.
- `/v1/sync/replace` is used for **keep local**; whatever is absent from the upload becomes a tombstone, and history is preserved.

## 📦 Limits

- Request body: up to **8 MB**.
- Individual payload: up to **1 MB**.
- Batch: up to **500** changes.

## 🧱 Payload compatibility

- Older post-its without `timeMinutes`, `tagIds`, `recurrence` or `occurrenceStatuses` use defaults.
- `seriesId` represents segments of the same series.
- Complete routines use `mode: "complete"` and nested `sections`.
- Older servers do not know `routine`/`routineExecution`; the app keeps those entities in the outbox.

## 🔐 Authentication

- Device token in the `Authorization: Bearer <token>` header.
- Tokens stored as SHA-256 and compared in constant time.
- Pairing uses a single-use token with a 5-minute TTL.
- Revocation returns **401** on the next sync.

## 📚 Related

- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sync & Conflicts]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]]
- [Stick2Server README](https://github.com/MikeMequis1/stick2server#readme)

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Back to server]]

:::
