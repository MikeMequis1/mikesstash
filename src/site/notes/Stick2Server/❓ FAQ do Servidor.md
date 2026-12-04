---
{"dg-publish":true,"permalink":"/stick2-server/faq-do-servidor/","title":{"pt":"❓ FAQ do Servidor","en":"❓ Server FAQ"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"❓ FAQ do Servidor","en":"❓ Server FAQ"},"navOrder":7}}
---


:::lang pt

## ❓ Perguntas frequentes

### O Stick2Server é obrigatório?

Não. Ele só é necessário se você quiser sincronizar dispositivos. Sem ele, o app continua local e pode usar backup JSON.

### Preciso de Docker?

Não, mas é o caminho recomendado. O servidor é um pacote Dart/shelf + SQLite e pode rodar com Dart 3.13+.

### Posso expor na internet?

A exposição esperada é LAN, Tailscale/VPN ou proxy HTTPS. Não publique a porta 8090 diretamente. Se usar proxy, mantenha TLS e autenticação nele.

### Qual a diferença entre ADMIN_TOKEN e token de dispositivo?

- `ADMIN_TOKEN` administra a página web e as rotas `/v1/admin/*`.
- O token de dispositivo autentica o sync de uma instalação.
- O token de pareamento é temporário, de uso único.

### O que acontece se eu revogar um dispositivo?

O próximo sync retorna **401**. Os dados locais permanecem; o dispositivo precisa parear de novo.

### Quantos dispositivos posso parear?

Não há um limite prático no app; cada instalação recebe seu próprio token. Revise e revogue dispositivos antigos.

### O servidor interpreta tags, recorrência ou rotinas?

Não. Ele armazena payloads opacos. Quem entende o domínio é o app.

### Preciso atualizar o servidor junto com o app?

Não sempre. O servidor 0.2.3 aceita clientes antigos. Mas rotinas exigem 0.2.2+ e execuções exigem 0.2.3+; abaixo disso, essas entidades ficam na outbox do app.

### O que é `serverId`?

É a identidade do servidor retornada pelo health e incluída no payload de pareamento. Ele ajuda a diagnosticar se o app está falando com a instância correta.

### O banco do servidor pode ser copiado a quente?

O caminho seguro é usar o backup SQLite (`sqlite3 ... ".backup ..."`) mostrado na página de instalação. Não copie o arquivo enquanto o container estiver escrevendo.

### Como faço backup?

Use o comando de backup do volume `stick2server-data` na página [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]].

### O servidor tem interface web?

Sim. Ela permite login com `ADMIN_TOKEN`, QR ao vivo, lista de dispositivos, renomear, revogar e alternar português/inglês.

### Há CI ou testes automáticos?

Não há CI. `dart analyze` e `dart test` são executados manualmente; o último registro da 0.2.3 foi de 20 testes aprovados.

### O servidor funciona em Raspberry Pi?

As imagens Docker são publicadas para `linux/amd64` e `linux/arm64`, então há suporte à arquitetura ARM64. O desempenho depende do volume de dados e do hardware.

### Posso usar HTTPS?

Sim, via proxy reverso com TLS. Ajuste `PUBLIC_URL` para a URL HTTPS para que o QR de pareamento carregue o endereço correto.

### Onde vejo os logs?

```bash
docker compose logs --tail=100 api
```

Os logs não devem conter tokens nem payloads.

## 🔗 Relacionados

- [[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Visão Geral do Servidor]]
- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]
- [[Stick2Planner/❓ FAQ\|❓ FAQ do Stick2Planner]]

---

[[🗓️ Stick2Planner\|< Voltar ao Stick2Planner]]

:::

:::lang en

## ❓ Frequently asked questions

### Is Stick2Server mandatory?

No. It is only needed if you want to sync devices. Without it, the app stays local and can use JSON backup.

### Do I need Docker?

No, but it is the recommended path. The server is a Dart/shelf + SQLite package and can run with Dart 3.13+.

### Can I expose it to the internet?

The intended exposure is LAN, Tailscale/VPN or an HTTPS proxy. Do not publish port 8090 directly. If using a proxy, keep TLS and authentication there.

### What is the difference between ADMIN_TOKEN and a device token?

- `ADMIN_TOKEN` administers the web page and `/v1/admin/*` routes.
- The device token authenticates one installation's sync.
- The pairing token is temporary and single-use.

### What happens if I revoke a device?

The next sync returns **401**. Local data remains; the device must pair again.

### How many devices can I pair?

There is no practical app-side limit; each installation gets its own token. Review and revoke old devices.

### Does the server interpret tags, recurrence or routines?

No. It stores opaque payloads. The app owns domain semantics.

### Do I need to update the server with the app?

Not always. Server 0.2.3 accepts older clients. But routines require 0.2.2+ and executions require 0.2.3+; below that, those entities stay in the app's outbox.

### What is `serverId`?

It is the server identity returned by health and included in the pairing payload. It helps diagnose whether the app is talking to the right instance.

### Can the server database be copied while running?

The safe path is the SQLite backup (`sqlite3 ... ".backup ..."`) shown on the installation page. Do not copy the file while the container is writing.

### How do I back up?

Use the `stick2server-data` volume backup command on [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]].

### Does the server have a web interface?

Yes. It supports `ADMIN_TOKEN` login, live QR, device list, rename, revoke and Portuguese/English switching.

### Is there CI or automated testing?

There is no CI. `dart analyze` and `dart test` are run manually; the last 0.2.3 record was 20 passing tests.

### Does it run on a Raspberry Pi?

Docker images are published for `linux/amd64` and `linux/arm64`, so ARM64 is supported. Performance depends on data volume and hardware.

### Can I use HTTPS?

Yes, through a TLS reverse proxy. Set `PUBLIC_URL` to the HTTPS URL so the pairing QR carries the correct address.

### Where are the logs?

```bash
docker compose logs --tail=100 api
```

Logs should not contain tokens or payloads.

## 🔗 Related

- [[Stick2Server/🎯 Visão Geral do Servidor\|🎯 Server Overview]]
- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]]
- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]
- [[Stick2Planner/❓ FAQ\|❓ Stick2Planner FAQ]]

---

[[🗓️ Stick2Planner\|< Back to Stick2Planner]]

:::
