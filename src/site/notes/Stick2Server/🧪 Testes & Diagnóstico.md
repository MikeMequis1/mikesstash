---
{"dg-publish":true,"permalink":"/stick2-server/testes-and-diagnostico/","title":{"pt":"🧪 Testes & Diagnóstico","en":"🧪 Tests & Diagnostics"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🧪 Testes & Diagnóstico","en":"🧪 Tests & Diagnostics"},"navOrder":6}}
---


:::lang pt

## ✅ Testes do servidor

No último registro da versão **0.2.3**:

```text
dart analyze  → sem problemas
dart test     → 20 testes aprovados
```

A suíte cobre autenticação, pareamento, idempotência, conflitos, paginação, revogação, validação, limites, rotinas completas, séries de tarefas recorrentes e histórico de execução.

Não há CI no repositório; os testes são executados manualmente.

## 🧪 Comandos

```bash
cd stick2server
dart pub get
dart analyze
dart test
```

Ou, com Docker:

```bash
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

## 🩺 Diagnóstico rápido

```bash
curl -fsS <PUBLIC_URL>/v1/health
docker compose ps
docker compose logs --tail=100 api
```

O health deve retornar `ok`, `version` e `serverId`. O `serverId` deve permanecer o mesmo após atualizar o container com o volume preservado.

## 🧯 Problemas comuns

| Sintoma | Causa provável | Ação |
| --- | --- | --- |
| `Failed host lookup` | DNS privado/MagicDNS no Android | Use `http://<ip>:8090` ou ajuste DNS/Tailscale |
| `Connection refused` | Porta/URL errada ou túnel fechado | Teste a conexão e confira a porta 8090 |
| **401** | Token revogado/expirado | Pareie de novo |
| Itens pendentes não diminuem | Servidor offline ou erro de rede | Veja o último erro e tente **Sincronizar agora** |
| QR expirado | Mais de 5 min ou já usado | Gere outro na página |
| Nome antigo do dispositivo | Pareamento anterior à atualização | Renomeie na página |
| Revisão necessária repetida | Contagens local/remoto divergem | Escolha manter local, manter remoto ou cancelar |
| Rotinas presas na outbox | Servidor < 0.2.2 | Atualize o Stick2Server |
| Execuções presas na outbox | Servidor < 0.2.3 | Atualize o Stick2Server |
| Pareamento falha no Linux | Sem Secret Service/keyring | Inicie GNOME Keyring/KWallet |
| Sync funciona no túnel USB e não no Wi-Fi | URL aponta para `127.0.0.1` | Pareie de novo com a URL da LAN/Tailscale |

## 🔍 Onde olhar no app

- **Configurações → Conexão e sincronização**: estado, pendências, último sync e erro.
- **Ícone de nuvem**: estado resumido.
- **Revisão necessária**: comparação local × remoto.
- **Testar conexão**: valida `/v1/health` sem parear.

## 📊 O que o sync compara

Post-its, notas, eventos, tarefas, tags e rotinas. Histórico é mostrado para contexto, mas é auditoria e não decide a revisão.

## 🛡️ Boas práticas

- Faça backup do volume SQLite antes de atualizar.
- Mantenha `ADMIN_TOKEN` e `.env` fora do Git.
- Prefira LAN/Tailscale ou proxy HTTPS.
- Revise dispositivos pareados periodicamente.
- Não publique a porta 8090 na internet.

## 📚 Relacionados

- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sincronização & Conflitos]]
- [[Stick2Planner/🧪 Testes & Validação\|🧪 Testes & Validação do app]]

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Voltar ao servidor]]

:::

:::lang en

## ✅ Server tests

Last recorded for **0.2.3**:

```text
dart analyze  → no issues
dart test     → 20 tests passed
```

The suite covers authentication, pairing, idempotency, conflicts, pagination, revocation, validation, limits, complete routines, recurring task series and execution history.

There is no CI in the repository; tests are run manually.

## 🧪 Commands

```bash
cd stick2server
dart pub get
dart analyze
dart test
```

Or, with Docker:

```bash
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

## 🩺 Quick diagnostics

```bash
curl -fsS <PUBLIC_URL>/v1/health
docker compose ps
docker compose logs --tail=100 api
```

Health should return `ok`, `version` and `serverId`. `serverId` should stay the same after updating the container with the volume preserved.

## 🧯 Common problems

| Symptom | Likely cause | Action |
| --- | --- | --- |
| `Failed host lookup` | Private DNS/MagicDNS on Android | Use `http://<ip>:8090` or fix DNS/Tailscale |
| `Connection refused` | Wrong port/URL or closed tunnel | Test the connection and check port 8090 |
| **401** | Revoked/expired token | Pair again |
| Pending items do not decrease | Server offline or network error | Check the last error and try **Sync now** |
| QR expired | More than 5 min or already used | Generate a new one on the page |
| Old device name | Paired before an update | Rename on the page |
| Review required repeats | Local/remote counts diverge | Choose keep local, keep remote or cancel |
| Routines stuck in the outbox | Server < 0.2.2 | Update Stick2Server |
| Executions stuck in the outbox | Server < 0.2.3 | Update Stick2Server |
| Pairing fails on Linux | No Secret Service/keyring | Start GNOME Keyring/KWallet |
| Sync works over USB tunnel but not Wi-Fi | URL points to `127.0.0.1` | Pair again with the LAN/Tailscale URL |

## 🔍 Where to look in the app

- **Settings → Connection and synchronization**: state, pending items, last sync and error.
- **Cloud icon**: summary state.
- **Review required**: local vs remote comparison.
- **Test connection**: validates `/v1/health` without pairing.

## 📊 What sync compares

Post-its, notes, events, tasks, tags and routines. History is shown for context, but it is audit data and does not decide the review.

## 🛡️ Good practices

- Back up the SQLite volume before updates.
- Keep `ADMIN_TOKEN` and `.env` out of Git.
- Prefer LAN/Tailscale or an HTTPS proxy.
- Review paired devices periodically.
- Do not publish port 8090 to the internet.

## 📚 Related

- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🔄 Sincronização & Conflitos\|🔄 Sync & Conflicts]]
- [[Stick2Planner/🧪 Testes & Validação\|🧪 App tests & validation]]

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Back to server]]

:::
