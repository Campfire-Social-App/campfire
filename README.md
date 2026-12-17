# Campfire

Alternativa privada e auto-hospedada ao Discord: voz, texto e (futuramente) vídeo/tela para um único servidor, hospedado por você e usado só pelo seu grupo de amigos.

Sem multi-tenancy, sem depender de infraestrutura de terceiros para o núcleo do produto — você sobe o servidor, gera convites, e é dono dos seus dados.

> Arquitetura completa e roadmap detalhado em [PLANO.md](PLANO.md).

---

## Stack

| Componente | Tecnologia |
| :--- | :--- |
| Cliente (desktop) | Tauri + React + TypeScript |
| Cliente (mobile) | Flutter + Dart (em construção) |
| Servidor (core) | Python + FastAPI |
| Bots | Python + FastAPI + yt-dlp + ffmpeg (serviço separado) |
| Voz/vídeo (SFU) | LiveKit (self-hosted, serviço separado) |
| Banco de dados | PostgreSQL |
| Reverse proxy / TLS | Caddy |
| Orquestração | Docker Compose |

O FastAPI cuida de autenticação, canais, mensagens e sinalização (WebSocket gateway); o LiveKit cuida exclusivamente da mídia em tempo real (WebRTC). Os clientes falam com os dois.

O serviço de `bots/` é um terceiro processo que se comporta como mais um cliente: loga com conta própria, fica online pelo gateway e publica áudio no LiveKit. Os clients nunca falam com ele — um `/play` vai para `POST /api/commands` no core, que valida quem pediu e repassa.

O cliente Flutter em `app/` é um segundo consumidor da mesma API, com a mesma cara e as mesmas funções — nada no servidor muda por causa dele. Plano de obra em [PLANO_FLUTTER.md](PLANO_FLUTTER.md).

---

## Escopo atual (MVP)

- [x] Convite por link/código + registro de usuário
- [x] Login com sessão JWT (access + refresh)
- [x] Canais de texto (mensagens, anexos)
- [x] Fotos, vídeos e arquivos (colar print, progresso, preview/player, download com nome original)
- [x] Gateway em tempo real (WebSocket) para mensagens e presença
- [x] Canais de voz via LiveKit (entrar/sair, mute, indicador de fala)
- [x] Mensagens diretas 1:1 (conversas privadas, com não-lidas, na barra da esquerda)
- [x] Chamadas de voz/vídeo dentro da DM (toque, aceitar/recusar, câmera e tela)
- [x] Bots com slash commands — o `yt-dlp` toca música no seu canal de voz
- [ ] Empacotamento do cliente + guia de deploy em VPS

Vídeo de câmera, compartilhamento de tela e modo live ficam para uma fase posterior — a infraestrutura de voz (LiveKit) já suporta os três nativamente, então essa fase é majoritariamente trabalho de cliente.

---

## Roadmap (fora do MVP)

Itens que a arquitetura já comporta, mas que não entram na v1:

- **Vídeo de câmera** nos canais de voz
- **Compartilhamento de tela**
- **Modo live/broadcast** (transmissão para audiência maior que a sala)
- **E2EE** no áudio/vídeo via WebRTC Insertable Streams
- **Transferência de arquivo P2P** direto entre clientes (WebRTC DataChannels), como alternativa ao upload centralizado
- **Cargos e permissões** por canal (hoje só existe admin vs. usuário comum)
- **Múltiplos servidores** por instância de cliente (hoje é um servidor por deploy)
- **Notificações push** para o app fechado/minimizado — pré-requisito de servidor
  para a chamada tocar com o app Flutter fechado (ver PLANO_FLUTTER.md §9)

---

## Estrutura do repositório

```
campfire/
  server/     # API FastAPI (auth, canais, mensagens, gateway, tokens LiveKit)
  bots/       # Serviço FastAPI dos bots (o primeiro é o yt-dlp, música na call)
  client/     # App desktop Tauri
  app/        # App mobile Flutter (Android/iOS; desktop de brinde)
  infra/      # docker-compose, config do LiveKit, Caddyfile
```

---

## Desenvolvimento local

Pré-requisitos: Docker, Node.js + npm, Rust (para o Tauri), Python 3.12+ + Poetry.

No Linux, o `tauri dev`/`tauri build` também precisa das libs de sistema do WebView
(`webkit2gtk`, `gtk3`, etc.) — veja https://tauri.app/start/prerequisites/#linux.

Para iniciar tudo com um único comando:

```bash
./run.sh          # serviços + cliente web: http://localhost:1420
./run.sh desktop  # alternativa desktop Tauri (requer Node 22 + Rust)
./run.sh rebuild  # reconstrói os containers após mudar o backend
./run.sh stop     # encerra os containers locais
```

O script usa `infra/docker-compose.dev.yml`, aguarda a API ficar saudável e não
depende das variáveis `DOMAIN`, `LIVEKIT_DOMAIN` e `POSTGRES_PASSWORD` do deploy
de produção. Se não houver Node.js 22 localmente, o modo web usa automaticamente
o container oficial do Node. Execute `./run.sh help` para ver logs, status e
demais comandos.

Inicialização manual, se preferir controlar cada processo:

```bash
# Stack de apoio (Postgres + LiveKit em modo dev)
docker compose -f infra/docker-compose.dev.yml up -d

# Servidor
cd server
poetry install
cp .env.example .env
poetry run alembic upgrade head
poetry run python -m app.cli create-admin --username admin --password <senha>
poetry run uvicorn app.main:app --reload

# Serviço de bots (opcional; sem ele o menu de "/" simplesmente não aparece)
cd bots
poetry install
poetry run uvicorn app.main:app --port 8100

# Cliente desktop
cd client
npm install
npm run tauri dev

# Cliente mobile
cd app
flutter pub get
flutter run
```

O `bots/` tem README próprio — como um bot é registrado e o que o `yt-dlp`
precisa (ffmpeg) — em [bots/README.md](bots/README.md).

O `app/` tem instruções próprias — código gerado, geração dos tokens de tema a
partir do CSS do cliente React — em [app/README.md](app/README.md).

---

## Deploy em produção

Notas de arquitetura em [PLANO.md](PLANO.md#8-notas-de-deploy-em-produção): Docker Compose com Caddy (TLS automático), LiveKit exposto num subdomínio próprio, backup de Postgres e uploads, e segredos gerenciados via `.env` fora do controle de versão.

### Esteira

Push no `master` que toque em `server/`, `bots/` ou `infra/` dispara o workflow [Deploy server](.github/workflows/deploy-server.yml): a suíte roda contra um Postgres real e, só se passar, o runner entra na VPS por SSH, deixa o repositório no commit testado e executa [`infra/deploy.sh`](infra/deploy.sh), que reconstrói a imagem, sobe o compose e espera `https://$DOMAIN/health` responder antes de dar o deploy por bom.

Secrets usados pelo workflow: `DEPLOY_SSH_KEY` (chave privada), `DEPLOY_HOST`, `DEPLOY_PORT`, `DEPLOY_USER`, `DEPLOY_KNOWN_HOSTS` (saída do `ssh-keyscan`, para o runner não confiar em qualquer host no IP).

Numa VPS que já existe, `BOT_PASSWORD` e `BOTS_SHARED_SECRET` são novos no
`infra/.env` — sem eles o deploy passa normalmente, só que sem bot (o serviço
sobe inerte e o menu de `/` não aparece). Para ligar o bot, acrescente as duas
linhas e rode `infra/deploy.sh` de novo:

```bash
cat >> /opt/campfire/infra/.env <<EOF
BOT_PASSWORD=$(openssl rand -hex 16)
BOTS_SHARED_SECRET=$(openssl rand -hex 24)
EOF
```

### Bootstrap da máquina (uma vez)

A esteira atualiza um servidor que já existe; ela não cria um do zero. Numa VPS nova:

```bash
# 1. Docker
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker

# 2. Código
git clone https://github.com/masioware/campfire.git /opt/campfire

# 3. Segredos — gerados na própria máquina, nunca versionados
cat > /opt/campfire/infra/.env <<EOF
POSTGRES_USER=campfire
POSTGRES_PASSWORD=$(openssl rand -hex 24)
POSTGRES_DB=campfire
JWT_SECRET=$(openssl rand -hex 32)
LIVEKIT_API_KEY=$(openssl rand -hex 12)
LIVEKIT_API_SECRET=$(openssl rand -hex 32)
BOT_PASSWORD=$(openssl rand -hex 16)
BOTS_SHARED_SECRET=$(openssl rand -hex 24)
DOMAIN=seudominio.com
LIVEKIT_DOMAIN=livekit.seudominio.com
FIRST_ADMIN_USERNAME=admin
FIRST_ADMIN_PASSWORD=<senha do primeiro admin>
EOF
chmod 600 /opt/campfire/infra/.env

# 4. Buffers de UDP — o LiveKit avisa no boot que o padrão do kernel é pequeno
#    demais para um SFU, e sob carga isso vira perda de pacote no áudio/vídeo
cat > /etc/sysctl.d/99-livekit.conf <<EOF
net.core.rmem_max=5000000
net.core.wmem_max=5000000
EOF
sysctl -p /etc/sysctl.d/99-livekit.conf

# 5. Primeira subida
cd /opt/campfire && infra/deploy.sh
```

O `.env` fica em `infra/`, não na raiz: o `docker compose -f infra/docker-compose.yml` usa o diretório do arquivo como project directory e é lá que ele procura.

Sem domínio próprio, `sslip.io` resolve qualquer nome terminado num IP para aquele IP (`DOMAIN=203.0.113.10.sslip.io`), e o Let's Encrypt emite certificado normalmente — o cliente precisa de TLS válido para falar `https://` com a API e `wss://` com o LiveKit. Trocar pelo domínio de verdade depois é editar essas duas linhas e rodar o deploy de novo.

Portas que precisam estar abertas: 443/TCP+UDP e 80/TCP (Caddy e o desafio do ACME), 7881/TCP (fallback RTC) e 7882/UDP (mídia do LiveKit).

---

## Distribuição do cliente (Windows e Linux)

O cliente se atualiza sozinho. O [updater do Tauri](https://tauri.app/plugin/updater/)
checa por versão nova na abertura e a cada 6 horas — a janela fecha para a
bandeja, então uma sessão dura dias e checar só no boot perderia quase toda
release. Quando há uma, um toast oferece atualizar; aceitando, o instalador
NSIS roda em modo `passive` (barra de progresso, sem cliques) e o app reabre já
atualizado. No Linux quem se atualiza é o AppImage; o `.deb` sai na mesma
release para quem prefere instalar pelo gerenciador de pacotes, e esse
pacote fica de fora do auto-update.

Cada release traz o instalador NSIS do Windows e o AppImage e o `.deb` do
Linux. Elas vêm de duas trilhas no [Build desktop client](.github/workflows/build-client.yml):

| Trilha | O que produz | Alimenta o auto-update? |
| :--- | :--- | :--- |
| Run manual (`workflow_dispatch`) | Draft pre-release rolante `campfire-dev` | Não |
| Tag `client-v*` | Release versionada, publicada | Sim |

Build de dev não vira update automático de propósito — é o link de teste
manual. O que o cliente instalado consulta é o `latest.json` da tag fixa
`client-latest`, que o workflow reescreve a cada release versionada. Essa tag
existe porque o GitHub só tem uma "latest release" por repositório, e este repo
também corta releases `app-v*` do cliente Flutter, que roubariam esse endereço.

### Cortar uma release

A versão declarada precisa bater com a tag, nos três arquivos — o updater
compara exatamente esse número, e o workflow falha na cara se algum divergir:

```bash
# client/src-tauri/tauri.conf.json, client/package.json, client/src-tauri/Cargo.toml
git commit -am "chore(client): v0.2.0"
git tag client-v0.2.0 && git push origin master client-v0.2.0
```

### Secrets do workflow

`TAURI_SIGNING_PRIVATE_KEY` e `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (vazia, se a
chave foi gerada sem senha). É a chave minisign que assina os artefatos de
update; a pública correspondente está fixada no `tauri.conf.json`, e o cliente
recusa qualquer pacote que não bata com ela. **Perder a privada significa não
conseguir mais atualizar ninguém** — quem já instalou passa a precisar
reinstalar na mão. Guarde uma cópia fora da máquina.

Gerar uma nova, se for o caso:

```bash
cd client && npx tauri signer generate -w ../.local/campfire-updater.key
```

O bundle é só NSIS (`.exe`); o MSI saiu porque o updater no MSI reabre o UAC a
cada atualização. Quem instalou um MSI antigo precisa instalar o `.exe` uma vez
— daí em diante é automático.

A assinatura Authenticode é um problema separado e continua em aberto: sem
certificado, o SmartScreen avisa na primeira instalação. Ele não bloqueia o
auto-update, e como só aparece uma vez, o auto-update na prática reduz a
exposição a esse aviso.

---

## Licença

A definir.
