---
{"dg-publish":true,"permalink":"/stick2-planner/funcionalidades/","title":{"pt":"✨ Funcionalidades","en":"✨ Features"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"✨ Funcionalidades","en":"✨ Features"},"navOrder":3}}
---


:::lang pt

## ✅ Disponíveis hoje

### 📅 Agenda visual

- Modos **dia, 4 dias e semana** em retrato; **semana, 2 semanas e mês** em paisagem.
- Eventos de vários dias como um único registro contínuo, dividido visualmente por semana.
- Arraste, redimensionamento, reordenação, criação rápida e folha completa do dia.
- Janela de 4 dias ancorada; grade mensal de 35 ou 42 células; dias de borda esmaecidos.
- Dias passados com tom discreto; seleção, “hoje” e alças acessíveis.
- Carrossel horizontal contínuo, com transição que acompanha o dedo.
- Seletor de mês/ano ao tocar no título do período.

### 🔁 Recorrência

- Diária, a cada N semanas, a cada N meses ou anual.
- Data final opcional, independente da duração da ocorrência.
- Conclusão/cancelamento por ocorrência ou pela série inteira.
- Divisão da série ao arrastar uma ocorrência: o trecho anterior termina antes da ocorrência movida e um novo segmento começa na nova data, preservando `seriesId` e os estados futuros.
- Tarefas também podem ser séries recorrentes.
- A pendência (`recurringTodo`) é um único registro que avança diariamente.

### ✅ Tarefas e Caixinha

- Tarefas com ou sem data, detalhes e vínculo com nota.
- Caixinha com busca, filtros por estado, “sem data”, filtros por tag e ordenação.
- Estados **ativa**, **concluída** e **cancelada**; concluir ou cancelar não apaga.
- Ações no detalhe e na Caixinha; “Abrir na Agenda” para itens com data.

### 🏷️ Tags

- Tags compartilhadas entre eventos e tarefas.
- Cinco tons derivados da paleta ativa.
- Gerenciamento de tags, criação e associação pela Caixinha.
- Filtro múltiplo na Caixinha e suporte a sync/backup.

### ✨ Feito

- Registro positivo de um único dia, com ícone de lápis e explicação curta.
- Sem tags, duração ou recorrência.
- Concluir, cancelar e redimensionar ficam indisponíveis de propósito.

### 📝 Notas

- Notas de texto em Markdown ou listas de checklist.
- Barra rápida: títulos, negrito, itálico, listas, citação, link, código e prévia.
- Prévia renderizada ao lado em telas largas e abaixo em telas estreitas.
- Seleção de linhas por toque longo, com barra de ações.
- **Snapshot de trecho:** cópia literal que não muda quando a nota muda.
- **Vínculo vivo:** o post-it aponta para a nota inteira e oferece “Abrir nota”.
- Navegação entre nota, Caixinha e Agenda sem duplicar registros.

### 🔁 Rotinas

- Formato **simples:** lista semanal com conclusão por dia.
- Formato **completo:** cards com título, horário inicial/final, horários intermediários e uma tarefa por intervalo.
- Identidade estável de cards e intervalos: dividir um horário preserva tarefa e conclusões do lado esquerdo; remover um limite une os vizinhos; se ambos tiverem tarefa, o usuário escolhe qual manter.
- Conclusão por dia, arraste para reordenar e exclusão por toque longo.
- Lembretes por frequência ou horários explícitos, com ação **Concluir**.
- Histórico de execução append-only, independente do checkbox atual.
- Dashboard com totais, sequência, média, evolução, barras por período, heatmap de 90 dias e totais por atividade.

### 🔔 Notificações

- Resumo diário dos próximos sete dias.
- Lembretes por item e por rotina, com antecedência configurável.
- Agendamento local no Android, sem internet.
- Alarme exato quando autorizado; caso contrário, entrega inexata.
- Ação de conclusão na notificação, registrando uma execução idempotente.
- Teste de notificação imediata e agendada em 10 segundos.

### 💾 Backup

- Exportação JSON versionada com checksum SHA-256 canônico.
- Importação transacional, com snapshot automático verificado antes de substituir os dados.
- Retenção dos cinco snapshots pré-importação mais recentes.
- Backups antigos de esquemas 4 a 13 são aceitos.

### 🔄 Sincronização opcional

- Pareamento por QR code ou código textual.
- Token individual por dispositivo, revogável.
- Sincronização manual/automática, com revisão local × remoto.
- Cópias de conflito para não perder conteúdo.
- Mesclagem de rotinas por elemento (cards, intervalos, tarefas e datas).
- Funciona com servidor próprio em LAN, VPN/Tailscale ou proxy HTTPS.

### 🎨 Interface

- Tema claro/escuro/sistema, seis paletas e português/inglês.
- Layout adaptativo para tablet, celular e desktop.
- Atalhos de teclado, menus de contexto e arraste imediato com mouse.
- Dicas globais, manter tela ligada e animações desligáveis.
- Acessibilidade: rótulos semânticos, alças de 24×24 dp e teste com texto 1.3×.

## 🟡 Em validação

- Sessão manual recente em aparelho Android para tags, rotinas, cards completos, lembretes/dashboard e carrossel.
- Revisão do build Windows em máquina limpa.
- Teste real da GUI Linux e publicação de artefatos atualizados.
- Recaptura das imagens atuais para o site.

## 🔜 Planejado / avaliado

- CalDAV/iCalendar/Radicale.
- Notificações agendadas no desktop.
- Conta pública, multiusuário ou nuvem.
- Posicionamento livre de post-its.
- Edição WYSIWYG de Markdown e abertura de links externos nas notas.
- Busca dedicada no caderno e undo de exclusão de nota.

## 🔗 Relacionados

- [[Stick2Planner/📱 Plataformas & Instalação\|📱 Plataformas & Instalação]]
- [[Stick2Planner/🔄 Sincronização\|🔄 Sincronização]]
- [[Stick2Planner/🧪 Testes & Validação\|🧪 Testes & Validação]]
- [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## ✅ Available today

### 📅 Visual calendar

- **Day, 4-day and week** modes in portrait; **week, 2-week and month** in landscape.
- Multi-day events as one continuous record, visually split by week.
- Drag, resize, reorder, quick creation and the full day sheet.
- Anchored 4-day window; 35- or 42-cell month grid; dimmed edge days.
- Past days with a discreet tint; selection, "today" and accessible handles.
- Continuous horizontal carousel that follows the finger.
- Month/year picker when tapping the period title.

### 🔁 Recurrence

- Daily, every N weeks, every N months or yearly.
- Optional end date, independent from occurrence duration.
- Completion/cancellation per occurrence or for the whole series.
- Series split when dragging an occurrence: the previous segment ends before the moved occurrence and a new segment starts on the new date, preserving `seriesId` and future states.
- Tasks can also be recurring series.
- The pending item (`recurringTodo`) is a single row advanced daily.

### ✅ Tasks and Inbox

- Tasks with or without a date, details and note links.
- Inbox with search, state filters, "no date", tag filters and sorting.
- States **active**, **done** and **cancelled**; completing or cancelling does not delete.
- Actions in the detail sheet and Inbox; "Open in Schedule" for dated items.

### 🏷️ Tags

- Shared tags between events and tasks.
- Five tones derived from the active palette.
- Tag management, creation and association from the Inbox.
- Multi-tag filtering in the Inbox and sync/backup support.

### ✨ Feat

- A positive single-day record, with a pencil icon and a short explanation.
- No tags, duration or recurrence.
- Completion, cancellation and resize are intentionally unavailable.

### 📝 Notes

- Markdown text notes or checklist lists.
- Quick bar: headings, bold, italic, lists, quote, link, code and preview.
- Rendered preview beside the editor on wide screens and below on narrow ones.
- Line selection via long press, with an action bar.
- **Excerpt snapshot:** a literal copy that does not change when the note changes.
- **Live link:** the post-it points to the whole note and offers "Open note".
- Navigation between note, Inbox and Schedule without duplicating records.

### 🔁 Routines

- **Simple** format: weekly list with per-day completion.
- **Complete** format: cards with title, start/end time, intermediate times and one task per interval.
- Stable card and interval identity: splitting a time preserves the left task and completions; removing a boundary merges neighbors; if both have tasks, the user chooses which one to keep.
- Per-day completion, drag reordering and hold-to-delete.
- Reminders by frequency or explicit times, with a **Done** action.
- Append-only execution history, independent from the current checkbox.
- Dashboard with totals, streak, average, evolution, period bars, 90-day heatmap and per-activity totals.

### 🔔 Notifications

- Daily summary for the next seven days.
- Per-item and per-routine reminders with configurable lead time.
- Local scheduling on Android, without internet.
- Exact alarm when authorized; otherwise inexact delivery.
- Completion action on the notification, recording an idempotent execution.
- Immediate and 10-second scheduled test notification.

### 💾 Backup

- Versioned JSON export with a canonical SHA-256 checksum.
- Transactional import with a verified automatic snapshot before replacing data.
- Retention of the five most recent pre-import snapshots.
- Older backups from schemas 4 through 13 are accepted.

### 🔄 Optional sync

- Pairing by QR code or text code.
- Individual, revocable device token.
- Manual/automatic sync with a local vs remote review.
- Conflict copies to avoid losing content.
- Routine merge by element (cards, intervals, tasks and dates).
- Works with a self-hosted server on LAN, VPN/Tailscale or an HTTPS proxy.

### 🎨 Interface

- Light/dark/system theme, six palettes and Portuguese/English.
- Adaptive layout for tablet, phone and desktop.
- Keyboard shortcuts, context menus and immediate mouse dragging.
- Global hints, keep-screen-awake and disableable animations.
- Accessibility: semantic labels, 24×24 dp handles and a 1.3× text test.

## 🟡 In validation

- A recent manual Android session for tags, routines, complete cards, reminders/dashboard and carousel.
- Windows build review on a clean machine.
- Real Linux GUI test and updated artifact publication.
- Recapture of current screenshots for the site.

## 🔜 Planned / evaluated

- CalDAV/iCalendar/Radicale.
- Scheduled desktop notifications.
- Public account, multiuser or cloud.
- Free positioning of post-its.
- WYSIWYG Markdown editing and opening external links inside notes.
- Dedicated notebook search and undo for note deletion.

## 🔗 Related

- [[Stick2Planner/📱 Plataformas & Instalação\|📱 Platforms & Installation]]
- [[Stick2Planner/🔄 Sincronização\|🔄 Synchronization]]
- [[Stick2Planner/🧪 Testes & Validação\|🧪 Tests & Validation]]
- [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]

---

[[🗓️ Stick2Planner\|< Back]]

:::
