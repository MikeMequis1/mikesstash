---
{"dg-publish":true,"permalink":"/stick2-planner/faq/","title":{"pt":"❓ FAQ","en":"❓ FAQ"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"❓ FAQ","en":"❓ FAQ"},"navOrder":8}}
---


:::lang pt

## ❓ Perguntas frequentes

### Preciso de conta?

Não. O Stick2Planner não exige conta, assinatura ou login em serviço de nuvem.

### Funciona sem internet?

Sim, por completo. Abrir, editar, buscar, reorganizar, fazer backup e restaurar funcionam offline. A internet só é usada na sincronização opcional.

### O servidor é obrigatório?

Não. O **Stick2Server** é opcional e auto-hospedado. Sem ele, cada dispositivo mantém seu banco local e pode usar backup JSON para portabilidade.

### Onde ficam meus dados?

Em `planner.sqlite`, no diretório de suporte de cada plataforma:

- Android: diretório privado do app;
- Windows: `%APPDATA%\com.example\Stick2Planner`;
- Linux: `$XDG_DATA_HOME/com.mikemequis1.planner`.

### Há versão para iPhone?

Não no estado atual. O código é Flutter, mas o projeto mantém alvos para Android, Windows e Linux.

### Linux tem instalador?

O script gera tar.gz, `.deb` e AppImage opcional. Os artefatos Linux ainda **não** estão publicados na release atual.

### Posso usar em vários dispositivos?

Sim, com o servidor próprio e pareamento por QR/código. Cada dispositivo recebe um token individual e revogável.

### O que acontece se dois dispositivos editarem o mesmo item?

- Entidades comuns: vence o maior `updatedAt`; a versão perdedora vira uma cópia `[Conflito]`.
- Rotinas: edições em elementos diferentes se combinam; o mesmo elemento alterado dos dois lados mantém o servidor e cria uma cópia local.
- Divergência de contagens exige escolha manual: manter local, manter remoto ou cancelar.

### O app sincroniza o arquivo SQLite?

Não. O arquivo local nunca é sincronizado diretamente. O sync é por entidades, e o backup JSON é o caminho de portabilidade.

### Posso usar CalDAV/iCalendar?

Ainda não. A interoperabilidade foi avaliada, mas não está implementada.

### Markdown tem editor visual?

Não. O editor mostra o Markdown bruto e uma prévia renderizada. Não é WYSIWYG.

### Por que “Feito” é diferente de uma tarefa concluída?

**Feito** é um registro positivo de um único dia: não aceita tags, duração ou recorrência e não pode ser concluído/cancelado. Uma tarefa concluída continua sendo uma tarefa.

### O projeto foi feito com IA?

O desenvolvimento usa forte apoio de IA, principalmente via **OpenCode**. A IA ajuda em implementação, investigação, refatoração, testes e documentação. Arquitetura, escopo, validação e a decisão final sobre o que entra continuam humanas.

### As imagens do site são atuais?

Ainda não. As capturas de `docs/validacao/` são de 03/11/2026 e serão substituídas por imagens da versão atual.

## 🔗 Relacionados

- [[Stick2Planner/🎯 Visão Geral do Planner\|🎯 Visão Geral]]
- [[Stick2Planner/📱 Plataformas & Instalação\|📱 Plataformas & Instalação]]
- [[Stick2Planner/🔄 Sincronização\|🔄 Sincronização]]
- [[Stick2Server/❓ FAQ do Servidor\|❓ FAQ do Servidor]]

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## ❓ Frequently asked questions

### Do I need an account?

No. Stick2Planner requires no account, subscription or cloud login.

### Does it work without internet?

Yes, completely. Opening, editing, searching, rearranging, backing up and restoring all work offline. The internet is only used for optional synchronization.

### Is the server mandatory?

No. **Stick2Server** is optional and self-hosted. Without it, each device keeps its local database and can use JSON backup for portability.

### Where is my data stored?

In `planner.sqlite`, inside each platform's application support directory:

- Android: app-private directory;
- Windows: `%APPDATA%\com.example\Stick2Planner`;
- Linux: `$XDG_DATA_HOME/com.mikemequis1.planner`.

### Is there an iPhone version?

Not in the current state. The code is Flutter, but the project targets Android, Windows and Linux.

### Does Linux have an installer?

The script produces tar.gz, `.deb` and an optional AppImage. Linux artifacts are **not** published in the current release yet.

### Can I use it on multiple devices?

Yes, with the self-hosted server and QR/code pairing. Each device gets an individual, revocable token.

### What happens if two devices edit the same item?

- Common entities: highest `updatedAt` wins; the losing version becomes a `[Conflict]` copy.
- Routines: edits to different elements combine; the same element changed on both sides keeps the server and creates a local copy.
- Count divergence requires a manual choice: keep local, keep remote or cancel.

### Does the app sync the SQLite file?

No. The local file is never synced directly. Sync is entity-based, and JSON backup is the portability path.

### Can I use CalDAV/iCalendar?

Not yet. Interoperability was evaluated but is not implemented.

### Does Markdown have a visual editor?

No. The editor shows raw Markdown and a rendered preview. It is not WYSIWYG.

### Why is “Feat” different from a completed task?

**Feat** is a positive single-day record: it rejects tags, duration and recurrence and cannot be completed/cancelled. A completed task is still a task.

### Was the project built with AI?

Development uses heavy AI assistance, primarily through **OpenCode**. AI helps with implementation, investigation, refactoring, testing and documentation. Architecture, scope, validation and the final call on what ships remain human-directed.

### Are the site images current?

Not yet. Screenshots in `docs/validacao/` date from 2026-11-03 and will be replaced with current-version images.

## 🔗 Related

- [[Stick2Planner/🎯 Visão Geral do Planner\|🎯 Overview]]
- [[Stick2Planner/📱 Plataformas & Instalação\|📱 Platforms & Installation]]
- [[Stick2Planner/🔄 Sincronização\|🔄 Synchronization]]
- [[Stick2Server/❓ FAQ do Servidor\|❓ Server FAQ]]

---

[[🗓️ Stick2Planner\|< Back]]

:::
