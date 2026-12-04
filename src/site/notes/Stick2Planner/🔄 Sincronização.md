---
{"dg-publish":true,"permalink":"/stick2-planner/sincronizacao/","title":{"pt":"🔄 Sincronização","en":"🔄 Synchronization"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🔄 Sincronização","en":"🔄 Synchronization"},"navOrder":5}}
---


:::lang pt

## 🔌 Visão geral

A sincronização é **opcional**. O Stick2Planner funciona inteiramente sem servidor; quando um **Stick2Server** próprio está configurado, as mudanças locais são enviadas e as remotas são baixadas.

```text
Stick2Planner                         Stick2Server
┌──────────────────┐                  ┌──────────────────┐
│ SQLite (fonte)   │  POST /v1/sync   │ SQLite           │
│ sync_outbox      │ ───────────────► │ payloads opacos  │
│ sync_bases       │ ◄─────────────── │ rev por item     │
│ token seguro     │  acks/conflitos  │ cursor + tokens  │
└──────────────────┘                  └──────────────────┘
```

- Entidades: `postIt`, `note`, `history`, `tag`, `routine`, `routineExecution`.
- O servidor não interpreta tags, recorrência, cards ou lembretes.
- A outbox local é gravada na mesma transação da mudança.
- O app pode ficar offline por tempo indeterminado.

## 🔐 Credenciais

| Credencial | Onde fica | Para quê |
| --- | --- | --- |
| `ADMIN_TOKEN` | `.env` do servidor | Login na página web e API administrativa |
| Token de pareamento | QR/código, TTL 5 min, uso único | Autorizar um dispositivo |
| Token de dispositivo | Armazenamento seguro do aparelho | Autenticar sync, stats e snapshot |

O `ADMIN_TOKEN` não é o token do dispositivo. O token do dispositivo não administra o servidor.

## 📲 Pareamento

1. Abra a página web do servidor e entre com `ADMIN_TOKEN`.
2. A página mostra um QR/código com URL, `serverId` e token de pareamento.
3. No app: **Configurações → Conexão e sincronização → Parear este dispositivo**.
4. Escaneie o QR (Android) ou cole o código.
5. O app salva a URL, troca o token por um token individual, ativa o sync automático e dispara um sync imediato.

Testar a conexão **não** pareia. Parear já configura. Sync só funciona depois do pareamento.

## 🔁 Quando sincroniza

- Após uma mudança local, com debounce de ~2 s.
- Ao retomar o app.
- Ao reconectar à rede.
- No botão **Sincronizar agora**.
- A cada ~15 min no Android via WorkManager (best-effort).
- No desktop, de forma oportunística enquanto o app está aberto.

## ⚖️ Revisão local × remoto

Antes de um sync, o app compara contagens de post-its, notas, eventos, tarefas, tags e rotinas. Se os dois lados têm dados e as contagens divergem, a operação para e oferece:

- **Manter local:** envia o conjunto local; o que só existe no servidor vira tombstone.
- **Manter remoto:** substitui o conteúdo local pelo snapshot do servidor.
- **Cancelar:** não altera nenhum lado.

O sync automático não decide sozinho: fica em **Revisão necessária** até o usuário escolher.

## 🧩 Conflitos

### Entidades comuns

Vence o maior `updatedAt`; empate ou conteúdo idêntico mantém o servidor. A versão perdedora vira uma cópia `[Conflito]`.

### Rotinas

Mesclagem de três vias (`base`, `local`, `servidor`) por IDs estáveis:

- edições em cards, intervalos, campos ou datas diferentes se combinam;
- o mesmo elemento alterado dos dois lados mantém o servidor e cria uma cópia local;
- cópias regeneram IDs de rotina, card e intervalo para não sobrescrever a original.

### Exclusões

- Tombstone do servidor com conteúdo local gera cópia antes de aplicar.
- Tombstone local não gera cópia.
- Ack só remove a outbox se o `changeId` não mudou.

## 🛡️ Offline e segurança

- Sem servidor, o app continua abrindo, editando, buscando e exportando.
- Falha de sync não bloqueia a UI; a outbox permanece e o erro aparece em Configurações.
- Token revogado retorna **401**; os dados locais permanecem e é preciso parear de novo.
- Tokens não entram em backups, logs ou no banco local.
- Exposição esperada: LAN, Tailscale/VPN ou proxy HTTPS. Não publique a porta 8090 diretamente na internet.

## 🧪 Compatibilidade

| Servidor | Comportamento |
| --- | --- |
| 0.2.2+ | Aceita a entidade `routine` |
| 0.2.3+ | Aceita `routineExecution` |
| < 0.2.2 | Rotinas ficam na outbox; o restante sincroniza |
| < 0.2.3 | Execuções ficam na outbox; rotinas ainda sincronizam em 0.2.2 |

## 📚 Páginas do servidor

- [[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Visão Geral do Servidor]]
- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sincronização & Conflitos]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]

Documentação técnica: [SYNC.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/SYNC.md).

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## 🔌 Overview

Synchronization is **optional**. Stick2Planner works entirely without a server; when a self-hosted **Stick2Server** is configured, local changes are pushed and remote changes are pulled.

```text
Stick2Planner                         Stick2Server
┌──────────────────┐                  ┌──────────────────┐
│ SQLite (source)  │  POST /v1/sync   │ SQLite           │
│ sync_outbox      │ ───────────────► │ opaque payloads  │
│ sync_bases       │ ◄─────────────── │ per-item rev     │
│ secure token     │  acks/conflicts  │ cursor + tokens  │
└──────────────────┘                  └──────────────────┘
```

- Entities: `postIt`, `note`, `history`, `tag`, `routine`, `routineExecution`.
- The server does not interpret tags, recurrence, cards or reminders.
- The local outbox is written in the same transaction as the change.
- The app can stay offline indefinitely.

## 🔐 Credentials

| Credential | Where it lives | Purpose |
| --- | --- | --- |
| `ADMIN_TOKEN` | server `.env` | Web page login and admin API |
| Pairing token | QR/code, 5 min TTL, single use | Authorize one device |
| Device token | device secure storage | Authenticate sync, stats and snapshot |

`ADMIN_TOKEN` is not the device token. The device token cannot administer the server.

## 📲 Pairing

1. Open the server web page and sign in with `ADMIN_TOKEN`.
2. The page shows a QR/code with URL, `serverId` and pairing token.
3. In the app: **Settings → Connection and synchronization → Pair this device**.
4. Scan the QR (Android) or paste the code.
5. The app saves the URL, exchanges the token for an individual token, enables automatic sync and starts an immediate sync.

Testing the connection does **not** pair. Pairing already configures. Sync only works after pairing.

## 🔁 When it syncs

- After a local change, with a ~2 s debounce.
- When the app resumes.
- When the network reconnects.
- On **Sync now**.
- Every ~15 min on Android via WorkManager (best effort).
- On desktop, opportunistically while the app is open.

## ⚖️ Local vs remote review

Before syncing, the app compares counts of post-its, notes, events, tasks, tags and routines. If both sides have data and the counts diverge, it stops and offers:

- **Keep local:** uploads the local set; items that only exist on the server become tombstones.
- **Keep remote:** replaces local content with the server snapshot.
- **Cancel:** changes neither side.

Automatic sync does not decide: it stays in **Review required** until the user chooses.

## 🧩 Conflicts

### Common entities

Highest `updatedAt` wins; ties or identical content keep the server. The losing version becomes a `[Conflict]` copy.

### Routines

Three-way merge (`base`, `local`, `server`) by stable IDs:

- edits to different cards, intervals, fields or dates combine;
- the same element changed on both sides keeps the server and creates a local copy;
- copies regenerate routine, card and interval IDs so they cannot overwrite the original.

### Deletions

- Server tombstone with local content creates a copy before applying.
- Local tombstone does not create a copy.
- Ack removes the outbox only if `changeId` is unchanged.

## 🛡️ Offline and security

- Without a server, the app still opens, edits, searches and exports.
- Sync failure does not block the UI; the outbox remains and the error appears in Settings.
- A revoked token returns **401**; local data remains and the device must pair again.
- Tokens are not written to backups, logs or the local database.
- Intended exposure: LAN, Tailscale/VPN or HTTPS proxy. Do not publish port 8090 directly to the internet.

## 🧪 Compatibility

| Server | Behavior |
| --- | --- |
| 0.2.2+ | Accepts the `routine` entity |
| 0.2.3+ | Accepts `routineExecution` |
| < 0.2.2 | Routines stay in the outbox; the rest syncs |
| < 0.2.3 | Executions stay in the outbox; routines still sync on 0.2.2 |

## 📚 Server pages

- [[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Server Overview]]
- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sync & Conflicts]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]

Technical documentation: [SYNC.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/SYNC.md).

---

[[🗓️ Stick2Planner\|< Back]]

:::
