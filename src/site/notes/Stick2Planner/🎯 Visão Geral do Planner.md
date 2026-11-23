---
{"dg-publish":true,"permalink":"/stick2-planner/visao-geral-do-planner/","title":{"pt":"🎯 Visão Geral do Planner","en":"🎯 Planner Overview"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🎯 Visão Geral do Planner","en":"🎯 Planner Overview"},"navOrder":1}}
---


:::lang pt

## 🧩 O problema

Aplicativos de agenda costumam separar três coisas que, na prática, andam juntas:

- o compromisso com data e hora;
- a tarefa solta, que pode nem ter data;
- a nota ou o contexto que explica a tarefa.

Muitos produtos também exigem conta, conexão permanente e deixam pouca previsibilidade sobre onde os dados ficam.

O **Stick2Planner** procura resolver isso com um único lugar para eventos, tarefas, pendências, rotinas e notas — com estados explícitos, persistência local e sincronização opcional.

## 💡 A proposta

- **Um post-it é a unidade visual.** Tarefa, evento, pendência recorrente e registro **Feito** compartilham a mesma linguagem.
- **O banco local é a fonte de verdade.** O app funciona sem servidor, sem conta e sem rede.
- **Sincronizar é opcional.** O Stick2Server existe para quem quer seus próprios dispositivos conversando, não para prender o app a uma nuvem.
- **O desktop é o mesmo produto.** Android, Windows e Linux compartilham UI adaptativa, domínio e esquema.
- **Nada é apagado silenciosamente.** Concluir ou cancelar preserva o registro; exclusões usam tombstones.

## 🎨 Princípios de design

### Ordem, não coordenadas

Os itens têm ordem por dia, mas não posição x/y livre. Isso mantém a leitura previsível em retrato, paisagem, tablet e desktop.

### Cor não é a única informação

As cores vêm da paleta e do tipo/estado, mas sempre acompanhadas de ícone, símbolo ou texto.

### Offline é o modo normal

A ausência de servidor não é um modo degradado. Abrir, editar, buscar, fazer backup e reorganizar funcionam sem rede.

### Desktop sem virar outro produto

O mesmo código se adapta: trilho lateral e atalhos no desktop, barra inferior no celular.

### Decisões reversíveis

O histórico e os tombstones preservam o que aconteceu. O backup JSON permite levar os dados para outro aparelho sem sincronizar o arquivo SQLite.

## 🚫 O que o projeto não é

- Não é uma suíte corporativa nem multiusuário.
- Não é um serviço de nuvem com conta pública.
- Não é um cliente CalDAV/iCalendar no estado atual.
- Não é um editor WYSIWYG de Markdown.
- Não é um sistema de post-its com posicionamento livre.

## 📌 Estado atual

| Item | Valor |
| --- | --- |
| Versão | **0.10.3+21** |
| Esquema | **SQLite v13** |
| Plataformas | Android, Windows, Linux |
| Servidor | Stick2Server **0.2.3** (opcional) |
| Testes | **364** na árvore atual |

## 📚 Próximos passos

- [[Stick2Planner/✨ Funcionalidades\|✨ Funcionalidades]]
- [[Stick2Planner/🧠 Arquitetura\|🧠 Arquitetura]]
- [[Stick2Planner/📱 Plataformas & Instalação\|📱 Plataformas & Instalação]]
- [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]
- [[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Stick2Server]]

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## 🧩 The problem

Calendar apps often separate three things that belong together:

- the appointment with date and time;
- the loose task, which may have no date at all;
- the note or context that explains the task.

Many products also require an account, a permanent connection and offer little predictability about where the data lives.

**Stick2Planner** addresses this with one place for events, tasks, pending items, routines and notes — with explicit states, local persistence and optional synchronization.

## 💡 The proposal

- **A post-it is the visual unit.** Task, event, recurring pending item and **Feat** record share the same language.
- **The local database is the source of truth.** The app works without a server, account or network.
- **Syncing is optional.** Stick2Server exists for people who want their own devices talking, not to lock the app to a cloud.
- **Desktop is the same product.** Android, Windows and Linux share an adaptive UI, domain and schema.
- **Nothing is silently erased.** Completing or cancelling keeps the record; deletions use tombstones.

## 🎨 Design principles

### Order, not coordinates

Items have a per-day order, not a free x/y position. This keeps reading predictable in portrait, landscape, tablet and desktop.

### Color is not the only information

Colors come from the palette and type/state, but are always paired with an icon, symbol or text.

### Offline is the normal mode

No server is not a degraded mode. Opening, editing, searching, backing up and rearranging all work without a network.

### Desktop without becoming another product

The same code adapts: side rail and shortcuts on desktop, bottom bar on phones.

### Reversible decisions

History and tombstones preserve what happened. JSON backup moves data to another device without syncing the SQLite file.

## 🚫 What the project is not

- It is not a corporate or multiuser suite.
- It is not a public cloud service.
- It is not a CalDAV/iCalendar client in the current state.
- It is not a WYSIWYG Markdown editor.
- It is not a free-positioning post-it board.

## 📌 Current state

| Item | Value |
| --- | --- |
| Version | **0.10.3+21** |
| Schema | **SQLite v13** |
| Platforms | Android, Windows, Linux |
| Server | Stick2Server **0.2.3** (optional) |
| Tests | **364** in the current tree |

## 📚 Next steps

- [[Stick2Planner/✨ Funcionalidades\|✨ Features]]
- [[Stick2Planner/🧠 Arquitetura\|🧠 Architecture]]
- [[Stick2Planner/📱 Plataformas & Instalação\|📱 Platforms & Installation]]
- [[Stick2Planner/📊 Status & Roadmap\|📊 Status & Roadmap]]
- [[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Stick2Server]]

---

[[🗓️ Stick2Planner\|< Back]]

:::
