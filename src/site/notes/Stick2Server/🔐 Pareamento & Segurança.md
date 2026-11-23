---
{"dg-publish":true,"permalink":"/stick2-server/pareamento-and-seguranca/","title":{"pt":"🔐 Pareamento & Segurança","en":"🔐 Pairing & Security"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🔐 Pareamento & Segurança","en":"🔐 Pairing & Security"},"navOrder":4}}
---


:::lang pt

## 🔑 Três credenciais diferentes

| Credencial | Onde fica | Para quê |
| --- | --- | --- |
| `ADMIN_TOKEN` | `.env` do servidor | Login na página web e rotas administrativas |
| Token de pareamento | QR/código; TTL 5 min; uso único | Autorizar um dispositivo |
| Token de dispositivo | Armazenamento seguro do app | Autenticar sync, stats e snapshot |

O `ADMIN_TOKEN` é uma senha administrativa. Ele **não** é o token do dispositivo e não deve ser colado no app.

## 📲 Fluxo de pareamento

1. Abra `PUBLIC_URL` no navegador.
2. Entre com `ADMIN_TOKEN`.
3. A página mostra:
   - QR de pareamento renovado enquanto aberta;
   - código textual equivalente;
   - dispositivos já pareados.
4. No app: **Configurações → Conexão e sincronização → Parear este dispositivo**.
5. Escaneie o QR (Android) ou cole o código.
6. O app troca o token temporário por um token individual.

O QR contém `{url, serverId, pairingToken}`. Expira em 5 minutos e só pode ser usado uma vez.

## 🖥️ Página web

- Login com `ADMIN_TOKEN`.
- Sessão em memória com cookie `HttpOnly` e `SameSite=Strict`.
- QR ao vivo, contador e renovação.
- Lista de dispositivos, último acesso, renomear e revogar.
- Interface português/inglês, trocada no cliente sem recarregar.
- Botão de sair encerra a sessão administrativa; não revoga dispositivos.

Renomear um dispositivo usa a API da página web (`/api/devices/<id>/label`) e não exige novo pareamento.

## 🚫 Revogação

- Cada instalação tem `deviceId` e token próprios.
- Revogar pela página remove o acesso imediatamente.
- O próximo sync retorna **401**.
- Os dados locais permanecem; o dispositivo precisa parear de novo.
- O nome inicial vem do modelo do aparelho e pode ser corrigido na página.

## 🖥️ CLI de apoio

```bash
docker compose exec api /app/bin/server pair 300
docker compose exec api /app/bin/server devices
docker compose exec api /app/bin/server revoke <deviceId>
```

O CLI é útil para automação e diagnóstico; a página web é o caminho normal.

## 🛡️ Segurança

- Tokens de dispositivo são armazenados como **SHA-256** e comparados em tempo constante.
- Tokens de pareamento são de uso único e expiram.
- Sem logs de tokens ou payloads.
- Corpo máximo de 8 MB, payload de 1 MB e lote de 500 mudanças.
- Exposição esperada: LAN, Tailscale/VPN ou proxy HTTPS.
- **Não** publique a porta 8090 diretamente na internet.
- Mantenha `.env` fora do Git e com permissões restritas.

## ⚠️ Se o ADMIN_TOKEN vazar

1. Gere outro valor.
2. Atualize `.env`.
3. Recrie o container com `docker compose up -d --force-recreate`.
4. Revise os dispositivos pareados e revogue o que não reconhecer.

Trocar o `ADMIN_TOKEN` encerra sessões web em memória, mas não revoga dispositivos já pareados.

## 📚 Relacionados

- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Instalação & Deploy]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entidades]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Voltar ao servidor]]

:::

:::lang en

## 🔑 Three different credentials

| Credential | Where it lives | Purpose |
| --- | --- | --- |
| `ADMIN_TOKEN` | server `.env` | Web login and administrative routes |
| Pairing token | QR/code; 5 min TTL; single use | Authorize one device |
| Device token | app secure storage | Authenticate sync, stats and snapshot |

`ADMIN_TOKEN` is an administrative password. It is **not** the device token and must not be pasted into the app.

## 📲 Pairing flow

1. Open `PUBLIC_URL` in a browser.
2. Sign in with `ADMIN_TOKEN`.
3. The page shows:
   - a pairing QR renewed while open;
   - the equivalent text code;
   - already-paired devices.
4. In the app: **Settings → Connection and synchronization → Pair this device**.
5. Scan the QR (Android) or paste the code.
6. The app exchanges the temporary token for an individual token.

The QR contains `{url, serverId, pairingToken}`. It expires in 5 minutes and can only be used once.

## 🖥️ Web page

- Login with `ADMIN_TOKEN`.
- In-memory session with an `HttpOnly`, `SameSite=Strict` cookie.
- Live QR, countdown and renewal.
- Device list, last access, rename and revoke.
- Portuguese/English UI switched on the client without reloading.
- Sign-out ends the administrative session; it does not revoke devices.

Renaming a device uses the web API (`/api/devices/<id>/label`) and does not require re-pairing.

## 🚫 Revocation

- Each installation has its own `deviceId` and token.
- Revoking from the page removes access immediately.
- The next sync returns **401**.
- Local data remains; the device must pair again.
- The initial name comes from the device model and can be corrected on the page.

## 🖥️ CLI support

```bash
docker compose exec api /app/bin/server pair 300
docker compose exec api /app/bin/server devices
docker compose exec api /app/bin/server revoke <deviceId>
```

The CLI is useful for automation and diagnostics; the web page is the normal path.

## 🛡️ Security

- Device tokens are stored as **SHA-256** and compared in constant time.
- Pairing tokens are single-use and expire.
- No token or payload logs.
- Body limit 8 MB, payload limit 1 MB and batch limit 500 changes.
- Intended exposure: LAN, Tailscale/VPN or an HTTPS proxy.
- **Do not** publish port 8090 directly to the internet.
- Keep `.env` out of Git and with restricted permissions.

## ⚠️ If ADMIN_TOKEN leaks

1. Generate a new value.
2. Update `.env`.
3. Recreate the container with `docker compose up -d --force-recreate`.
4. Review paired devices and revoke anything you do not recognize.

Changing `ADMIN_TOKEN` ends in-memory web sessions but does not revoke already-paired devices.

## 📚 Related

- [[Stick2Server/🚀 Instalação & Deploy\|🚀 Installation & Deployment]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entities]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Back to server]]

:::
