---
{"dg-publish":true,"permalink":"/stick2-server/instalacao-and-deploy/","title":{"pt":"🚀 Instalação & Deploy","en":"🚀 Installation & Deployment"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"🚀 Instalação & Deploy","en":"🚀 Installation & Deployment"},"navOrder":2}}
---


:::lang pt

## ✅ Pré-requisitos

- Docker + Docker Compose (recomendado), ou Dart 3.13+ para rodar localmente.
- Uma máquina acessível pelo dispositivo: LAN, Tailscale/VPN ou proxy HTTPS.
- Porta **8090** livre (ou outra, configurada no Compose).
- Um `ADMIN_TOKEN` forte.
- `PUBLIC_URL` com o endereço que o celular/desktop usará.

## ⚡ Início rápido

No repositório do servidor:

```bash
cp .env.example .env
# edite ADMIN_TOKEN e PUBLIC_URL

docker compose pull
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:8090/v1/health
```

O Compose usa a imagem `ghcr.io/mikemequis1/stick2server:latest` e verifica o registry ao iniciar. Para fixar uma versão, use `STICK2SERVER_IMAGE`.

## 🔑 Variáveis

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `PORT` | `8090` | Porta HTTP |
| `DB_PATH` | `data/planner-server.sqlite` | Arquivo SQLite |
| `ADMIN_TOKEN` | — | Obrigatório para página web e admin |
| `PUBLIC_URL` | — | URL mostrada no pareamento |

### Gerar o ADMIN_TOKEN

```bash
dart run bin/server token
# alternativa: openssl rand -hex 32
```

Coloque o valor em `.env` e recrie o serviço:

```bash
docker compose up -d --force-recreate
```

Conferir o valor no host:

```bash
grep '^ADMIN_TOKEN=' .env
```

Nunca versione o `.env` real.

## 💾 Volume e backup

O volume nomeado `stick2server-data` guarda o SQLite. Exemplo de backup:

```bash
docker run --rm -v stick2server-data:/data -v "$PWD/backups:/backup" \
  debian:bookworm-slim sh -c 'apt-get update -qq && apt-get install -y -qq sqlite3 >/dev/null && sqlite3 /data/planner-server.sqlite ".backup /backup/planner-$(date +%F).sqlite"'
```

## 🔁 Migrar uma instalação antiga

Se o stack antigo usava `stick2planner_planner-data`:

```bash
# pare o stack antigo
docker compose down

docker volume create stick2server-data
docker run --rm \
  -v stick2planner_planner-data:/from \
  -v stick2server-data:/to \
  alpine sh -c 'cp -a /from/. /to/'

docker compose up -d
```

## 🌐 Exposição

- **LAN:** use `PUBLIC_URL=http://<ip-da-lan>:8090`.
- **Tailscale/VPN:** use a URL do host na tailnet e mantenha o acesso privado.
- **Proxy HTTPS:** aponte o proxy para a porta 8090; mantenha TLS/autenticação no proxy.
- **Nunca** publique a porta 8090 diretamente na internet.

Se o endereço mudar, ajuste `PUBLIC_URL` e recrie o container; o QR de pareamento carrega essa URL.

## 🧪 Verificação

```bash
curl -fsS <PUBLIC_URL>/v1/health
docker compose ps
docker compose logs --tail=100 api
```

O health deve retornar `ok`, `version` e `serverId`.

## 📚 Relacionados

- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pareamento & Segurança]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entidades]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Testes & Diagnóstico]]
- [README do Stick2Server](https://github.com/MikeMequis1/stick2server#readme)

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Voltar ao servidor]]

:::

:::lang en

## ✅ Prerequisites

- Docker + Docker Compose (recommended), or Dart 3.13+ for a local run.
- A machine reachable by the device: LAN, Tailscale/VPN or an HTTPS proxy.
- Free port **8090** (or another port configured in Compose).
- A strong `ADMIN_TOKEN`.
- `PUBLIC_URL` with the address the phone/desktop will use.

## ⚡ Quick start

In the server repository:

```bash
cp .env.example .env
# edit ADMIN_TOKEN and PUBLIC_URL

docker compose pull
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:8090/v1/health
```

Compose uses the `ghcr.io/mikemequis1/stick2server:latest` image and checks the registry on startup. To pin a version, set `STICK2SERVER_IMAGE`.

## 🔑 Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8090` | HTTP port |
| `DB_PATH` | `data/planner-server.sqlite` | SQLite file |
| `ADMIN_TOKEN` | — | Required for web page and admin |
| `PUBLIC_URL` | — | URL shown during pairing |

### Generate the ADMIN_TOKEN

```bash
dart run bin/server token
# alternative: openssl rand -hex 32
```

Write the value to `.env` and recreate the service:

```bash
docker compose up -d --force-recreate
```

Check the value on the host:

```bash
grep '^ADMIN_TOKEN=' .env
```

Never commit the real `.env`.

## 💾 Volume and backup

The named volume `stick2server-data` holds SQLite. Backup example:

```bash
docker run --rm -v stick2server-data:/data -v "$PWD/backups:/backup" \
  debian:bookworm-slim sh -c 'apt-get update -qq && apt-get install -y -qq sqlite3 >/dev/null && sqlite3 /data/planner-server.sqlite ".backup /backup/planner-$(date +%F).sqlite"'
```

## 🔁 Migrate an old deployment

If the old stack used `stick2planner_planner-data`:

```bash
# stop the old stack
docker compose down

docker volume create stick2server-data
docker run --rm \
  -v stick2planner_planner-data:/from \
  -v stick2server-data:/to \
  alpine sh -c 'cp -a /from/. /to/'

docker compose up -d
```

## 🌐 Exposure

- **LAN:** use `PUBLIC_URL=http://<lan-ip>:8090`.
- **Tailscale/VPN:** use the host URL on the tailnet and keep access private.
- **HTTPS proxy:** forward to port 8090; keep TLS/authentication at the proxy.
- **Never** publish port 8090 directly to the internet.

If the address changes, update `PUBLIC_URL` and recreate the container; the pairing QR carries that URL.

## 🧪 Verification

```bash
curl -fsS <PUBLIC_URL>/v1/health
docker compose ps
docker compose logs --tail=100 api
```

Health should return `ok`, `version` and `serverId`.

## 📚 Related

- [[Stick2Server/🔐 Pareamento & Segurança\|🔐 Pairing & Security]]
- [[Stick2Server/🔌 API & Entidades\|🔌 API & Entities]]
- [[Stick2Server/🧪 Testes & Diagnóstico\|🧪 Tests & Diagnostics]]
- [Stick2Server README](https://github.com/MikeMequis1/stick2server#readme)

---

[[Stick2Server/🎯 Visão Geral do Servidor\|< Back to server]]

:::
