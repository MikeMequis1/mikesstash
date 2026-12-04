---
{"dg-publish":true,"permalink":"/stick2-planner/arquitetura/","title":{"pt":"🧠 Arquitetura","en":"🧠 Architecture"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🧠 Arquitetura","en":"🧠 Architecture"},"navOrder":2}}
---


:::lang pt

## 🏗️ Visão em camadas

```text
features (UI)
    ↓
app (controllers, composição, serviços)
    ↓
domain (entidades, regras, casos de uso)
    ↑
data (Drift, repositórios, backup, sync)
```

- **`features`** — páginas, diálogos, folhas, gestos e atalhos.
- **`app`** — `AppScope`, controllers `ChangeNotifier`, navegação, notificações, tokens e coordenação do sync.
- **`domain`** — entidades, calendário, recorrência, validação, rollover e regras de rotina. Dart puro.
- **`data`** — Drift, repositórios, mapeadores, backup e motor de sincronização.
- **`core`** — `DateOnly`, `Clock`, JSON canônico, formatação e capacidades de plataforma.

## 🧠 Estado

O app usa `ChangeNotifier` + `ListenableBuilder`, sem Riverpod/Bloc. `AppScope` injeta os controllers na árvore. Cada ação passa por um controller; widgets não acessam repositórios diretamente.

O `PlannerController` serializa mutações para que arrastes e edições rápidas não intercalem transações. Mover e redimensionar atualizam a UI de forma otimista e restauram o estado anterior se a gravação falhar.

## 🗄️ Persistência

- **Drift + SQLite**, arquivo `planner.sqlite` no diretório de suporte da plataforma.
- Esquema **v13**, com migrações desde a v1.
- WAL, `busy_timeout` e chaves estrangeiras para lidar com escrita concorrente.
- 18 tabelas, agrupadas em preferências, post-its/histórico, notas/linhas, tags, rotinas, lembretes/execuções e metadados de sync.

### Modelo conceitual

- **Post-it:** tarefa, evento, pendência recorrente ou Feito; datas, recorrência, ocorrências, tags, horário, lembrete, vínculo com nota e ordem.
- **Nota:** Markdown ou linhas de checklist; snapshots e vínculos vivos ficam no post-it.
- **Tag:** definição compartilhada; o post-it guarda os IDs.
- **Rotina:** simples (itens + conclusões) ou completa (cards + intervalos + tarefas + conclusões), com lembretes e histórico de execução.
- **Sync:** outbox, revisões aplicadas, bases de mesclagem e estado do dispositivo/servidor.

## 📅 Calendário e recorrência

- Datas usam `DateOnly` (`yyyy-MM-dd`), evitando deslocamentos de fuso/DST.
- Horários e lembretes usam minutos locais desde a meia-noite.
- Ocorrências recorrentes são cópias virtuais da série, não linhas separadas.
- Uma série dividida usa dois ou mais registros com o mesmo `seriesId`.
- `recurringTodo` é a exceção: um único registro que avança diariamente.

## 🔄 Sincronização

O servidor é opcional e armazena payloads opacos por entidade, com revisão monotônica e cursor de mudanças.

- Entidades: `postIt`, `note`, `history`, `tag`, `routine`, `routineExecution`.
- A outbox local é gravada na mesma transação da mudança de domínio.
- Push usa `baseRev`; pull devolve mudanças após o cursor.
- Conflitos comuns: maior `updatedAt` vence; empate mantém o servidor; a versão perdedora vira cópia `[Conflito]`.
- Rotinas usam mesclagem de três vias por IDs estáveis.
- Aplicação, acks, revisões e cursor são gravados em uma transação local.

Detalhes completos: [[Stick2Planner/🔄 Sincronização\|🔄 Sincronização]] e [[Stick2Server/🎯 Visão Geral do Servidor\|Stick2Server]].

## 🧱 Decisões que ainda moldam o código

| Decisão | Motivo | Consequência |
| --- | --- | --- |
| Drift + SQLite | Relações, transações, migrações e testes em memória | Codegen obrigatório; código gerado versionado |
| `ChangeNotifier` + `AppScope` | App pequeno, composição explícita | Fiação manual de listeners |
| `DateOnly` | Evitar DST/fuso nas regras de calendário | Horários separados em minutos locais |
| `sortOrder` | Layout legível em qualquer tela | Sem posicionamento livre |
| Tombstones | Histórico e sync precisam da exclusão | Consultas filtram `deletedAt` |
| Nota/rotina atômicas | Evitar estruturas parciais no sync | Payloads maiores; servidor agnóstico |
| Mesclagem por ID | Edições independentes não devem gerar conflito | `sync_bases` é necessário |
| Execuções sem FK | Excluir rotina não apaga histórico | Execuções órfãs são intencionais |
| Servidor opcional | Offline-first é requisito | Sync tolera ausência e versões antigas |
| Desktop como alvo Flutter | Um domínio e um esquema | Plugins nativos são condicionais |

## 📚 Documentação técnica

- [ARCHITECTURE.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/ARCHITECTURE.md)
- [DEVELOPMENT.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/DEVELOPMENT.md)
- [SYNC.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/SYNC.md)

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## 🏗️ Layered view

```text
features (UI)
    ↓
app (controllers, composition, services)
    ↓
domain (entities, rules, use cases)
    ↑
data (Drift, repositories, backup, sync)
```

- **`features`** — pages, dialogs, sheets, gestures and shortcuts.
- **`app`** — `AppScope`, `ChangeNotifier` controllers, navigation, notifications, tokens and sync coordination.
- **`domain`** — entities, calendar, recurrence, validation, rollover and routine rules. Pure Dart.
- **`data`** — Drift, repositories, mappers, backup and the sync engine.
- **`core`** — `DateOnly`, `Clock`, canonical JSON, formatting and platform capability checks.

## 🧠 State

The app uses `ChangeNotifier` + `ListenableBuilder`, without Riverpod/Bloc. `AppScope` injects controllers into the tree. Every action goes through a controller; widgets do not access repositories directly.

`PlannerController` serializes mutations so rapid drags and edits cannot interleave transactions. Move and resize update the UI optimistically and restore the previous state if the write fails.

## 🗄️ Persistence

- **Drift + SQLite**, `planner.sqlite` in the platform application support directory.
- Schema **v13**, with migrations from v1.
- WAL, `busy_timeout` and foreign keys for concurrent writes.
- 18 tables grouped into settings, post-its/history, notes/lines, tags, routines, reminders/executions and sync metadata.

### Conceptual model

- **Post-it:** task, event, recurring pending item or Feat; dates, recurrence, occurrences, tags, time, reminder, note link and order.
- **Note:** Markdown or checklist lines; snapshots and live links live on the post-it.
- **Tag:** shared definition; the post-it stores IDs.
- **Routine:** simple (items + completions) or complete (cards + intervals + tasks + completions), with reminders and execution history.
- **Sync:** outbox, applied revisions, merge bases and device/server state.

## 📅 Calendar and recurrence

- Dates use `DateOnly` (`yyyy-MM-dd`), avoiding timezone/DST shifts.
- Times and reminders use local minutes since midnight.
- Recurring occurrences are virtual copies of the series, not separate rows.
- A split series uses two or more rows sharing `seriesId`.
- `recurringTodo` is the exception: one row advanced daily.

## 🔄 Synchronization

The server is optional and stores opaque payloads per entity, with a monotonic revision and a change cursor.

- Entities: `postIt`, `note`, `history`, `tag`, `routine`, `routineExecution`.
- The local outbox is written in the same transaction as the domain change.
- Push uses `baseRev`; pull returns changes after the cursor.
- Common conflicts: highest `updatedAt` wins; ties keep the server; the losing version becomes a `[Conflict]` copy.
- Routines use a three-way merge by stable IDs.
- Apply, acks, revisions and cursor are written in one local transaction.

Full details: [[Stick2Planner/🔄 Sincronização\|🔄 Synchronization]] and [[Stick2Server/🎯 Visão Geral do Servidor\|Stick2Server]].

## 🧱 Decisions that still shape the code

| Decision | Reason | Consequence |
| --- | --- | --- |
| Drift + SQLite | Relations, transactions, migrations and in-memory tests | Codegen required; generated code committed |
| `ChangeNotifier` + `AppScope` | Small app, explicit composition | Manual listener wiring |
| `DateOnly` | Avoid timezone/DST in calendar rules | Times kept as local minutes |
| `sortOrder` | Readable on any screen | No free positioning |
| Tombstones | History and sync need deletion facts | Queries filter `deletedAt` |
| Atomic note/routine | Avoid partial sync structures | Larger payloads; server stays agnostic |
| Merge by ID | Independent edits should not conflict | `sync_bases` is required |
| Executions without FK | Deleting a routine must not erase history | Orphan executions are intentional |
| Optional server | Offline-first is a requirement | Sync tolerates absence and old versions |
| Desktop as a Flutter target | One domain and schema | Native plugins are conditional |

## 📚 Technical documentation

- [ARCHITECTURE.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/ARCHITECTURE.md)
- [DEVELOPMENT.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/DEVELOPMENT.md)
- [SYNC.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/SYNC.md)

---

[[🗓️ Stick2Planner\|< Back]]

:::
