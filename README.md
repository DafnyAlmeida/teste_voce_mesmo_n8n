# Projeto de Automação com n8n, WAHA, Redis e PostgreSQL

Este projeto usa **Docker Compose** para subir um ambiente com:

* **n8n**: ferramenta de automação visual;
* **WAHA**: integração com WhatsApp;
* **Redis**: armazenamento temporário/cache;
* **PostgreSQL**: banco de dados;
* **Pasta `files`**: pasta compartilhada entre o computador e o container do n8n.

---

## Estrutura do projeto

```text
meu-projeto/
├── docker-compose.yml
├── .env.example
├── .env
├── .gitignore
└── files/
    └── .gitkeep
```

> O arquivo `.env` não deve ser enviado para o GitHub, pois contém senhas, chaves de API e configurações privadas.

---

## O que você precisa instalar

Antes de rodar o projeto, instale:

### 1. Docker Desktop

Necessário para executar os containers do projeto.

Baixe e instale o Docker Desktop para seu sistema operacional.

Após instalar, abra o Docker Desktop e deixe ele rodando em segundo plano.

Para testar se o Docker está funcionando, rode no terminal:

```bash
docker --version
```

E também:

```bash
docker compose version
```

---

### 2. Git

Necessário para baixar o projeto do GitHub.

Para testar se está instalado, rode:

```bash
git --version
```

---

### 3. Conta/OpenAI API Key

O projeto usa uma chave da OpenAI no n8n.

Você precisa criar uma chave e colocar no arquivo `.env`:

```env
OPENAI_API_KEY=sua_chave_aqui
```

Nunca envie essa chave para o GitHub.

---

### 4. Cloudflare Tunnel — opcional

Use o Cloudflare Tunnel se quiser expor o n8n para receber webhooks externos.

Para uso apenas local, não é obrigatório.

---

### 5. Ollama — opcional

Use o Ollama se quiser rodar modelos de IA localmente no seu computador, sem depender apenas da OpenAI.

O n8n está dentro do Docker, mas o Ollama pode rodar direto no computador. Nesse caso, o n8n acessa o Ollama usando:

```env
OLLAMA_BASE_URL=http://host.docker.internal:11434
```

#### Instalar no Windows

1. Acesse o site oficial do Ollama.
2. Baixe o instalador para Windows.
3. Instale normalmente.
4. Depois de instalar, abra o terminal ou PowerShell e teste:

```bash
ollama --version
```

## Baixar modelos no Ollama

Depois de instalar o Ollama, baixe pelo menos um modelo.

### Modelo leve recomendado

Bom para computadores mais fracos:

```bash
ollama pull llama3.2:1b
```

Para rodar:

```bash
ollama run llama3.2:1b
```

---

### Modelo equilibrado

Bom para testes gerais:

```bash
ollama pull llama3.2
```

Para rodar:

```bash
ollama run llama3.2
```

---

### Modelo para programação

Bom para código e ajuda com programação:

```bash
ollama pull qwen2.5-coder:7b
```

Para rodar:

```bash
ollama run qwen2.5-coder:7b
```

---

## Testar se o Ollama está funcionando

Rode:

```bash
ollama run llama3.2:1b
```

Depois digite uma mensagem, por exemplo:

```text
Explique o que é Docker de forma simples.
```

Se o modelo responder, o Ollama está funcionando.

---

## Configurar o Ollama no n8n

Como o n8n está rodando dentro do Docker, use esta URL no `.env`:

```env
OLLAMA_BASE_URL=http://host.docker.internal:11434
```

Dentro do n8n, quando for criar uma credencial do Ollama, use a mesma URL:

```text
http://host.docker.internal:11434
```

Se o n8n não conseguir conectar, confirme se o Ollama está aberto no computador e se o modelo já foi baixado.

---

## Passo a passo para rodar o projeto

### 1. Baixar o projeto

Clone o repositório:

```bash
git clone LINK_DO_REPOSITORIO
```

Entre na pasta do projeto:

```bash
cd NOME_DA_PASTA
```

---

### 2. Criar o arquivo `.env`

Copie o arquivo `.env.example` para `.env`.

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

No Linux, macOS ou Git Bash:

```bash
cp .env.example .env
```

---

### 3. Editar o arquivo `.env`

Abra o arquivo `.env` e configure as informações do projeto.

Exemplo:

```env
# Redis
REDIS_USER=default
REDIS_PASSWORD=default
REDIS_PORT=6379

# Postgres
POSTGRES_USER=default
POSTGRES_PASSWORD=default
POSTGRES_DB=default
POSTGRES_PORT=5432

# WAHA
WHATSAPP_HOOK_URL=http://n8n:5678/webhook/webhook
WHATSAPP_DEFAULT_ENGINE=GOWS
WHATSAPP_HOOK_EVENTS=message
WAHA_NO_API_KEY=true
WAHA_DASHBOARD_NO_PASSWORD=true
WHATSAPP_SWAGGER_NO_PASSWORD=true
WHATSAPP_FILES_LIFETIME=0
WAHA_PORT=3000

# n8n
OPENAI_API_KEY=coloque_sua_chave_aqui
OLLAMA_BASE_URL=http://host.docker.internal:11434
WEBHOOK_URL=http://localhost:5678/
N8N_HOST=localhost
N8N_PROTOCOL=http
N8N_PORT=5678
GENERIC_TIMEZONE=America/Sao_Paulo
N8N_LOG_LEVEL=debug
N8N_SECURE_COOKIE=false
N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE=true
```

---

### 4. Criar a pasta `files`

A pasta `files` é usada para compartilhar arquivos entre seu computador e o n8n.

Se ela ainda não existir, crie:

```bash
mkdir files
```

Dentro dela, mantenha o arquivo `.gitkeep`:

```text
files/.gitkeep
```

Essa pasta será acessível dentro do container do n8n em:

```text
/files
```

Exemplo:

Se você colocar um arquivo no computador em:

```text
files/documento.pdf
```

Dentro do n8n ele poderá ser acessado como:

```text
/files/documento.pdf
```

---

### 5. Subir os containers

Com o Docker Desktop aberto, rode:

```bash
docker compose up -d
```

Esse comando baixa as imagens e inicia os serviços em segundo plano.

---

### 6. Verificar se tudo está rodando

Use:

```bash
docker compose ps
```

Você deve ver os serviços:

```text
redis
postgres
waha
n8n
```

---

## Acessar os serviços

### WAHA

Abra no navegador:

```text
http://localhost:3000
```

No painel do WAHA, você poderá criar/conectar uma sessão do WhatsApp.

---

## Usando com Cloudflare Tunnel

Se quiser expor o n8n para a internet usando Cloudflare Tunnel, rode o tunnel e copie o link gerado.

Exemplo de link:

```text
https://seu-link.trycloudflare.com
```

Depois altere o `.env`:

```env
WEBHOOK_URL=https://seu-link.trycloudflare.com/
N8N_HOST=seu-link.trycloudflare.com
N8N_PROTOCOL=https
N8N_SECURE_COOKIE=false
```

Depois reinicie os containers:

```bash
docker compose down
docker compose up -d
```

No WAHA, o webhook pode continuar usando o endereço interno do Docker:

```env
WHATSAPP_HOOK_URL=http://n8n:5678/webhook/webhook
```

Isso funciona porque o WAHA e o n8n estão no mesmo `docker-compose`.

---

## Comandos úteis

### Subir o projeto

```bash
docker compose up -d
```

### Parar o projeto

```bash
docker compose down
```

### Ver logs de todos os serviços

```bash
docker compose logs -f
```

### Ver logs apenas do n8n

```bash
docker compose logs -f n8n
```

### Ver logs apenas do WAHA

```bash
docker compose logs -f waha
```

### Reiniciar tudo

```bash
docker compose restart
```

### Recriar os containers

```bash
docker compose down
docker compose up -d
```

---

## Cuidados importantes

### Não envie o `.env` para o GitHub

O arquivo `.env` contém informações sensíveis, como:

* chave da OpenAI;
* senhas do banco;
* links de webhook;
* configurações pessoais.

Por isso, o `.gitignore` deve conter:

```gitignore
.env
files/*
!files/.gitkeep
```

---

### Não coloque chaves direto no `docker-compose.yml`

Errado:

```yaml
OPENAI_API_KEY: sk-xxxxxxxx
```

Certo:

```yaml
OPENAI_API_KEY: ${OPENAI_API_KEY}
```

E a chave fica no `.env`:

```env
OPENAI_API_KEY=sua_chave_aqui
```

---

### A pasta `files` não deve enviar arquivos pessoais

A pasta `files` existe para uso local.

Por isso, o `.gitignore` ignora os arquivos dentro dela e mantém apenas o `.gitkeep`.

---

## Possíveis problemas

### Erro: porta já está em uso

Se aparecer erro dizendo que uma porta já está ocupada, altere a porta no `.env`.

Exemplo:

```env
N8N_PORT=5679
```

Depois suba novamente:

```bash
docker compose down
docker compose up -d
```

---

### O WAHA não envia mensagem para o n8n

Confira se o webhook está correto no `.env`:

```env
WHATSAPP_HOOK_URL=http://n8n:5678/webhook/webhook
```

E confirme se o workflow do n8n está ativo e usando o caminho correto do webhook.

---

### O Cloudflare mudou o link

Links do `trycloudflare.com` costumam mudar quando o tunnel é reiniciado.

Sempre que o link mudar, atualize no `.env`:

```env
WEBHOOK_URL=https://novo-link.trycloudflare.com/
N8N_HOST=novo-link.trycloudflare.com
N8N_PROTOCOL=https
```

Depois reinicie:

```bash
docker compose down
docker compose up -d
```

---

## Finalização

Depois de seguir os passos, o ambiente estará pronto para usar:

* n8n em `http://localhost:5678`;
* WAHA em `http://localhost:3000`;
* arquivos compartilhados na pasta `files`;
* variáveis privadas protegidas no `.env`.

Bom projeto! 🚀