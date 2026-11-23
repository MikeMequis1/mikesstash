---
{"dg-publish":true,"permalink":"/stick2-planner/testes-and-validacao/","title":{"pt":"🧪 Testes & Validação","en":"🧪 Tests & Validation"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🧪 Testes & Validação","en":"🧪 Tests & Validation"},"navOrder":6}}
---


:::lang pt

## 🤖 Automação

Estado em 19/11/2026:

```text
flutter analyze  → sem problemas
flutter test     → 364 testes aprovados
```

O número inclui dois testes de regressão de uma correção pós-release do destaque do dia ativo e do toque no dia selecionado. Os artefatos publicados da 0.10.3 são anteriores a essa correção.

O Stick2Server 0.2.3 teve, no último registro, `dart analyze` limpo e **20 testes** aprovados.

## 🧪 O que a suíte cobre

| Área | Cobertura |
| --- | --- |
| Domínio | datas, períodos, recorrência, validação, rollover, faixas de eventos, intervalos de rotina |
| Banco | repositórios, transações/rollback, chaves estrangeiras, migrações v1 → v13 |
| Backup | JSON canônico, checksum, esquemas 4–13, round-trip, snapshots |
| Sync | outbox, coalescência, push/pull, conflitos, dois dispositivos, merge de rotina, dedupe |
| UI | agenda, arraste, redimensionamento, Caixinha, notas/editor, rotinas, configurações |
| Acessibilidade | rótulos semânticos e texto 1.3× |
| Carga | 200 post-its na visão de mês |
| Offline | permissões de internet apenas para sync opcional; sem foreground service |

## ✅ Builds

| Alvo | Versão | Artefato |
| --- | --- | --- |
| Android arm64 | 0.10.3 | APK (~30 MB) |
| Android universal | 0.10.3 | APK (~84 MB) |
| Windows x64 | 0.10.3 | ZIP portátil (~15 MB) |
| Windows x64 | 0.10.3 | MSIX não assinado (~15 MB) |
| Linux x64 | 0.6.2 | tar.gz, `.deb`, AppImage (não publicado) |

Build não é validação funcional. O APK de release usa assinatura de debug até que um keystore real seja configurado.

## 📱 Validação manual

### Android

- Tablet físico Android 16 / HyperOS 3.0, 3200×2136, tema escuro.
- Etapas 1–6 exercitadas em 03/11/2026: abertura, agenda, criação/edição, arraste, redimensionamento, estados, Caixinha, notas/Markdown e navegação.
- Notificações verificadas na 0.4.1 em 10/11/2026: teste imediato e agendado em 10 s.

### O que ainda falta

- Sessão manual da 0.10.3 no Android: tags, rotinas, cards completos, lembretes/dashboard, divisão de séries e carrossel.
- Revisão do Windows em máquina limpa: telas, mouse/teclado, DPI, backup e caminho de dados.
- Teste real da GUI Linux, incluindo Secret Service/keyring.
- File picker de backup em aparelho físico.
- TalkBack, caneta, teclado físico e multitouch contínuo.

## ⚠️ Limitações de validação

- Sem CI; analyze, testes e builds são manuais.
- Sem benchmark em aparelhos fracos.
- Capturas de tela de 03/11/2026 estão desatualizadas.
- O teste de carga é um widget test de 200 itens, não um benchmark de produção.

## 🔗 Relacionados

- [[Stick2Planner/✨ Funcionalidades\|✨ Funcionalidades]]
- [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]
- [QUALITY.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/QUALITY.md)

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## 🤖 Automation

State on 2026-11-19:

```text
flutter analyze  → no issues
flutter test     → 364 tests passed
```

The count includes two regression tests for a post-release fix to the active-day highlight and selected-day tap. The published 0.10.3 artifacts predate that fix.

Stick2Server 0.2.3 last recorded `dart analyze` clean and **20 tests** passing.

## 🧪 What the suite covers

| Area | Coverage |
| --- | --- |
| Domain | dates, periods, recurrence, validation, rollover, event lanes, routine intervals |
| Database | repositories, transactions/rollback, foreign keys, migrations v1 → v13 |
| Backup | canonical JSON, checksum, schemas 4–13, round-trip, snapshots |
| Sync | outbox, coalescing, push/pull, conflicts, two devices, routine merge, dedupe |
| UI | calendar, drag, resize, Inbox, notes/editor, routines, settings |
| Accessibility | semantic labels and 1.3× text |
| Load | 200 post-its in month view |
| Offline | internet permissions only for optional sync; no foreground service |

## ✅ Builds

| Target | Version | Artifact |
| --- | --- | --- |
| Android arm64 | 0.10.3 | APK (~30 MB) |
| Android universal | 0.10.3 | APK (~84 MB) |
| Windows x64 | 0.10.3 | Portable ZIP (~15 MB) |
| Windows x64 | 0.10.3 | Unsigned MSIX (~15 MB) |
| Linux x64 | 0.6.2 | tar.gz, `.deb`, AppImage (not published) |

A build is not functional validation. The release APK uses debug signing until a real keystore is configured.

## 📱 Manual validation

### Android

- Physical Android 16 / HyperOS 3.0 tablet, 3200×2136, dark theme.
- Stages 1–6 exercised on 2026-11-03: launch, calendar, creation/editing, drag, resize, states, Inbox, notes/Markdown and navigation.
- Notifications verified on 0.4.1 on 2026-11-10: immediate and 10-second scheduled tests.

### Still missing

- A manual 0.10.3 Android session: tags, routines, complete cards, reminders/dashboard, series split and carousel.
- Windows review on a clean machine: screens, mouse/keyboard, DPI, backup and data path.
- Real Linux GUI test, including Secret Service/keyring.
- Backup file picker on a physical device.
- TalkBack, stylus, physical keyboard and sustained multi-touch.

## ⚠️ Validation limits

- No CI; analyze, tests and builds are manual.
- No benchmark on low-end devices.
- Screenshots from 2026-11-03 are outdated.
- The load test is a 200-item widget test, not a production benchmark.

## 🔗 Related

- [[Stick2Planner/✨ Funcionalidades\|✨ Features]]
- [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]
- [QUALITY.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/QUALITY.md)

---

[[🗓️ Stick2Planner\|< Back]]

:::
