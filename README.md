# Clima Bot — n8n Workflow

Bot de previsão do tempo para Telegram. O usuário envia o nome de uma cidade e recebe uma resposta gerada por IA com as condições climáticas atuais.

## Fluxo do workflow

```
Telegram (mensagem com nome da cidade)
  → Geocoding API (OpenWeatherMap) → cidade encontrada?
      ├── Não → responde "Cidade não encontrada"
      └── Sim → Weather API (OpenWeatherMap)
                  → Google Gemini (gera texto natural)
                  → Telegram (envia resposta)
```

---

## Pré-requisitos

- Docker e Docker Compose instalados
- Um bot criado no Telegram (via [@BotFather](https://t.me/BotFather))
- Chave de API do [OpenWeatherMap](https://openweathermap.org/api)
- Chave de API do [Google Gemini (AI Studio)](https://aistudio.google.com/app/apikey)
- Um domínio ou IP público apontando para o servidor (necessário para webhooks do Telegram)

---

## 1. Configurar variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
# Domínio onde o n8n estará acessível (somente host, SEM http:// ou https://)
DOMAIN_NAME=seu.dominio.com

# Banco de dados PostgreSQL
DB_USER=n8n_admin
DB_PASSWORD=troque_por_uma_senha_forte
DB_NAME=n8n_database

# Chave de criptografia do n8n (string aleatória, mín. 32 caracteres)
# Gere com: openssl rand -hex 32
N8N_ENCRYPTION_KEY=sua_chave_de_criptografia_aqui

# Segredo JWT para gerenciamento de usuários
# Gere com: openssl rand -hex 32
JWT_SECRET=seu_segredo_jwt_aqui

# Chave da API do OpenWeatherMap
OPENWEATHER_API_KEY=sua_chave_openweathermap_aqui
```

> **Atenção:** `DOMAIN_NAME` deve conter apenas o host (ex: `meuserver.com`), sem protocolo. O docker-compose já monta a URL como `https://${DOMAIN_NAME}/`.

### Gerar chaves seguras

```bash
# N8N_ENCRYPTION_KEY
openssl rand -hex 32

# JWT_SECRET
openssl rand -hex 32
```

---

## 2. Subir os serviços

```bash
docker compose up -d
```

Acesse o n8n em `https://seu.dominio.com` e crie sua conta de administrador.

---

## 3. Configurar credenciais no n8n

Navegue até **Settings → Credentials** e crie as seguintes credenciais:

### 3.1 Telegram

| Campo | Valor |
|-------|-------|
| Tipo | `Telegram API` |
| Nome sugerido | `Telegram account` |
| Access Token | Token fornecido pelo @BotFather (ex: `123456:ABC-DEF1234...`) |

**Como obter o token:**
1. Abra o Telegram e converse com [@BotFather](https://t.me/BotFather)
2. Envie `/newbot` e siga as instruções
3. Copie o token exibido no final

### 3.2 Google Gemini (PaLM)

| Campo | Valor |
|-------|-------|
| Tipo | `Google PaLM API` |
| Nome sugerido | `Google Gemini(PaLM) Api account` |
| API Key | Chave gerada no Google AI Studio |

**Como obter a chave:**
1. Acesse [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Clique em **Create API key**
3. Copie a chave gerada

---

## 4. Configurar a variável de ambiente da API do clima

A chave do OpenWeatherMap é passada como variável de ambiente (`OPENWEATHER_API_KEY`) no `.env` e referenciada diretamente no workflow via `$env.OPENWEATHER_API_KEY`. Não é necessário criar uma credencial separada no n8n para ela.

> Se o workflow exibir `[ERROR: access to env vars denied]`, confirme que `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` está definido no `.env` ou no `docker-compose.yml`.

---

## 5. Importar o workflow

1. No n8n, vá em **Workflows → Import from file**
2. Selecione o arquivo `clima bot.json`
3. Após importar, abra o workflow e vincule as credenciais:
   - No nó **Telegram Trigger1** → selecione `Telegram account`
   - No nó **Send a text message** → selecione `Telegram account`
   - No nó **Message a model** → selecione `Google Gemini(PaLM) Api account`
4. Ative o workflow com o botão **Active** (canto superior direito)

---

## 6. Usar o bot

Abra o Telegram, encontre seu bot e envie o nome de uma cidade:

```
São Paulo
```

O bot responderá com a previsão do tempo gerada pelo Gemini.

---

## Solução de problemas

| Problema | Causa provável | Solução |
|----------|----------------|---------|
| Bot não responde | Webhook não registrado | Verifique se `DOMAIN_NAME` está correto e o n8n está acessível publicamente |
| "Cidade não encontrada" | Nome da cidade inválido ou fora do Brasil | Tente o nome completo da cidade em português |
| `[ERROR: access to env vars denied]` | Variável de ambiente bloqueada | Confirme `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` e reinicie com `docker compose up -d` |
| Erro 401 na API do clima | Chave OpenWeatherMap inválida | Verifique `OPENWEATHER_API_KEY` no `.env`; chaves novas podem levar até 2h para ativar |
| Erro na credencial Gemini | Modelo indisponível ou chave inválida | Confirme a chave no AI Studio e se o modelo `gemini-3-flash-preview` está disponível na sua região |

---

## Serviços do Docker Compose

| Serviço | Função | Porta |
|---------|--------|-------|
| `db` | PostgreSQL 16 — armazena workflows e logs | interno |
| `redis` | Redis 7.2 — fila de execução entre main e worker | 6379 |
| `n8n-main` | Interface web e agendador | 5678 |
| `n8n-worker` | Executor de workflows em fila | interno |
