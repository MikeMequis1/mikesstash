---
{"dg-publish":true,"permalink":"/stick2-server/sincronizacao-and-conflitos/","title":{"pt":"🔄 Sincronização & Conflitos","en":"🔄 Sync & Conflicts"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🔄 Sincronização & Conflitos","en":"🔄 Sync & Conflicts"},"navOrder":5}}
---


:::lang pt

## 🔁 Uma rodada de sync

```text
1. App lê a outbox e o cursor local
2. POST /v1/sync { since, changes }
3. Servidor aplica o que tem baseRev atual
4. Servidor devolve acks, conflicts e changes após o cursor
5. App aplica mudanças, resolve conflitos e grava cursor
```

A aplicação local é transacional: pull, acks, revisões e cursor entram juntos. Falha de rede mantém outbox e cursor intactos.

## 🧱 Revisão e idempotência

- Cada entidade tem `rev` monotônica.
- `baseRev` é a revisão que o dispositivo conhece.
- Se `baseRev` não é atual, o servidor devolve `conflicts` com a versão dele.
- `changeId` identifica a tentativa; reenviar o mesmo ID devolve o ack anterior.
- `updatedAt` é usado pelo app para desempatar entidades comuns, não pelo servidor.

## ⚖️ Conflitos comuns

Para post-its, notas e tags:

1. O app compara `updatedAt`.
2. O maior vence.
3. Empate ou conteúdo idêntico mantém o servidor.
4. A versão perdedora vira uma cópia `[Conflito] <título>` com novo UUID.
5. Se o local venceu, o app alinha `baseRev` e reenvia uma vez.

Notas copiadas recebem novas IDs de linha. Um tombstone do servidor com conteúdo local gera cópia antes de aplicar; um tombstone local não gera cópia.

## 🧩 Conflitos de rotina

Rotinas usam três vias:

- `base`: último payload aceito pelo servidor (`sync_bases`);
- `local`: outbox atual;
- `server`: versão devolvida no conflito.

A mesclagem é recursiva por ID:

- campos escalares por campo;
- listas de itens/cards/intervalos por ID estável;
- datas de conclusão como conjunto.

Edições independentes se combinam. O mesmo elemento alterado dos dois lados mantém o servidor e cria uma cópia local `[Conflito]`. Cópias regeneram IDs de rotina, card e intervalo.

## 🧹 Exclusões

- `deletedAt` viaja no payload.
- O servidor guarda o tombstone.
- O app remove ou preserva conforme a origem.
- Histórico de execução não é apagado ao excluir a rotina.

## ⚖️ Manter local × manter remoto

Antes do merge, o app compara contagens de dados ativos. Se divergirem e não houver mudanças locais pendentes:

| Escolha | Efeito |
| --- | --- |
| **Manter local** | `POST /v1/sync/replace`; o que só existe no servidor vira tombstone |
| **Manter remoto** | `GET /v1/sync/snapshot`; substitui o conteúdo local |
| **Cancelar** | Nada muda |

O sync automático não escolhe sozinho: fica em **Revisão necessária**.

## 🛡️ Falhas

- Servidor offline: outbox e cursor permanecem.
- 401: token revogado; parear de novo.
- Servidor antigo: entidades desconhecidas ficam na outbox.
- Falha ao aplicar pull: transação local é revertida.
- Sync nunca bloqueia a interface.

## 🧪 Cobertura automatizada

O app testa convergência entre dois dispositivos, conflito com cópia, vitória local com reenvio, tags, segmentos de série, rotinas completas, mesclagem por elemento e dedupe de execução.

## 📚 Relacionados

- [[Stick2Planner/🔄 Sincronização\|🔄 Sincronização no app]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entidades]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Voltar ao servidor]]

:::

:::lang en

## 🔁 One sync round

```text
1. App reads the outbox and local cursor
2. POST /v1/sync { since, changes }
3. Server applies changes whose baseRev is current
4. Server returns acks, conflicts and changes after the cursor
5. App applies changes, resolves conflicts and stores the cursor
```

Local application is transactional: pull, acks, revisions and cursor are committed together. A network failure leaves outbox and cursor intact.

## 🧱 Revision and idempotency

- Each entity has a monotonic `rev`.
- `baseRev` is the revision the device knows.
- If `baseRev` is not current, the server returns `conflicts` with its version.
- `changeId` identifies the attempt; resending the same ID returns the previous ack.
- `updatedAt` is used by the app to break ties for common entities, not by the server.

## ⚖️ Common conflicts

For post-its, notes and tags:

1. The app compares `updatedAt`.
2. The highest wins.
3. A tie or identical content keeps the server.
4. The losing version becomes a `[Conflict] <title>` copy with a new UUID.
5. If local won, the app aligns `baseRev` and resends once.

Copied notes get new line IDs. A server tombstone with local content creates a copy before applying; a local tombstone does not create a copy.

## 🧩 Routine conflicts

Routines use three-way merge:

- `base`: last payload accepted by the server (`sync_bases`);
- `local`: current outbox;
- `server`: version returned in the conflict.

The merge is recursive by ID:

- scalar fields by field;
- item/card/interval lists by stable ID;
- completion dates as a set.

Independent edits combine. The same element changed on both sides keeps the server and creates a local `[Conflict]` copy. Copies regenerate routine, card and interval IDs.

## 🧹 Deletions

- `deletedAt` travels in the payload.
- The server stores the tombstone.
- The app removes or preserves according to the source.
- Execution history is not erased when a routine is deleted.

## ⚖️ Keep local vs keep remote

Before merging, the app compares active counts. If they diverge and there are no pending local changes:

| Choice | Effect |
| --- | --- |
| **Keep local** | `POST /v1/sync/replace`; items only on the server become tombstones |
| **Keep remote** | `GET /v1/sync/snapshot`; replaces local content |
| **Cancel** | Nothing changes |

Automatic sync does not choose: it stays in **Review required**.

## 🛡️ Failures

- Server offline: outbox and cursor remain.
- 401: revoked token; pair again.
- Old server: unknown entities stay in the outbox.
- Pull application failure: local transaction rolls back.
- Sync never blocks the UI.

## 🧪 Automated coverage

The app tests two-device convergence, conflict copies, local win with resend, tags, series segments, complete routines, element-level merge and execution dedupe.

## 📚 Related

- [[Stick2Planner/🔄 Sincronização\|🔄 Sync in the app]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entities]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Back to server]]

:::
