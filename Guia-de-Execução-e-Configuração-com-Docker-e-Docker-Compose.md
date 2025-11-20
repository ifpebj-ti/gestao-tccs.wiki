# 🐳 Guia de Execução e Configuração com Docker e Docker Compose

Este documento descreve o processo completo para configurar e executar o ambiente do projeto utilizando **Docker** e **Docker Compose**. Ele inclui a construção de containers para o frontend (Next.js), backend (.NET), e um proxy reverso (Nginx).


## 📦 Pré-requisitos

Antes de iniciar, verifique se os seguintes requisitos estão instalados em sua máquina:

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/)


## 📁 Estrutura de Pastas Esperada

```
/
├── backend/
│   ├── Dockerfile
│   └── (projetos .NET e arquivos relacionados)
│
├── frontend/
│   ├── Dockerfile
│   └── (projeto Next.js e arquivos relacionados)
│
├── prometheus/
│   ├── prometheus.yml
|
├── promtail/
│   ├── promtail-config.yml
|
├── docker-compose-prod.yml
├── docker-compose-observability.yml
├── docker-compose-management.yml
├── docker-compose-npm.yml
└── docker-compose-development.yml
```
## 🌐 Dockerfile Frontend

Configuração do dockerfile para imagem do frontend

```dockerfile
# Etapa 1: Build da aplicação
FROM node:22-alpine AS builder

# Define diretório de trabalho
WORKDIR /app

# Copia os arquivos de dependência primeiro para aproveitar o cache
COPY package*.json ./

# Instala as dependências
RUN npm install

# Copia o restante da aplicação
COPY . ./

# Compila o projeto Next.js para produção
RUN npm run build

# Etapa 2: Imagem leve para rodar a aplicação
FROM node:18-alpine AS runner

# Define diretório de trabalho
WORKDIR /app

# Copia apenas arquivos essenciais do build anterior
COPY --from=builder /app/package.json ./
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/node_modules ./node_modules

# Comando padrão ao iniciar o container
CMD ["npm", "start"]
```

## 🌐 Dockerfile Backend

Configuração do dockerfile para imagem do backend

```dockerfile
# Etapa de build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

# Copia a solução e os arquivos de projeto
COPY ./gestaotcc.sln ./
COPY ./gestaotcc.WebApi/gestaotcc.WebApi.csproj ./gestaotcc.WebApi/
COPY ./gestaotcc.Application/gestaotcc.Application.csproj ./gestaotcc.Application/
COPY ./gestaotcc.Domain/gestaotcc.Domain.csproj ./gestaotcc.Domain/
COPY ./gestaotcc.Infra/gestaotcc.Infra.csproj ./gestaotcc.Infra/

# Restaura dependências
RUN dotnet restore

# Copia tudo
COPY . .

# Publica a aplicação
RUN dotnet publish ./gestaotcc.WebApi/gestaotcc.WebApi.csproj -c Release -o /app/out

# Etapa de runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build /app/out .

ENTRYPOINT ["dotnet", "gestaotcc.WebApi.dll"]
```

## 🔑 Variáveis de Ambiente

Antes de configurar o docker compose, você precisa criar um arquivo .env (utilize o .env.example como modelo) com as seguintes variáveis de ambiente:

## ✅ Variáveis de Ambiente Necessárias

Antes de rodar o Docker Compose, defina as seguintes variáveis de ambiente:

| Variável                            | Descrição                                                                 |
|-------------------------------------|---------------------------------------------------------------------------|
| `ASPNETCORE_ENVIRONMENT`           | Define o ambiente de execução do backend (`Development` ou `Production`) |
| `POSTGRES_USER`                    | Nome de usuário do banco de dados PostgreSQL                             |
| `POSTGRES_PASSWORD`                | Senha do usuário do banco de dados                                       |
| `POSTGRES_DB`                      | Nome do banco de dados PostgreSQL                                        |
| `PORT_MACHINE_BACKEND`             | Porta exposta na máquina para o backend (ex: `8080`)                     |
| `PORT_MACHINE_FRONTEND`            | Porta exposta na máquina para o frontend (ex: `3000`)                    |
| `PORT_MACHINE_POSTGRES`            | Porta exposta na máquina para o PostgreSQL (ex: `5432`)                  |
| `ConnectionStrings__DefaultConnection` | String de conexão completa com o banco PostgreSQL                    |
| `JWT_SETTINGS__TOKEN_KEY`          | Chave secreta usada para assinar o token JWT                             |
| `JWT_SETTINGS__ACCESSTOKEN_EXPIRATION_TIME` | Tempo de expiração do token de acesso em minutos             |
| `MailSettings__Host`               | Host do servidor SMTP                                                    |
| `MailSettings__Port`               | Porta do servidor SMTP                                                   |
| `MailSettings__Name`               | Nome que aparecerá como remetente nos e-mails                           |
| `MailSettings__EmailId`            | Endereço de e-mail remetente                                            |
| `MailSettings__UserName`           | Nome de usuário para autenticação SMTP                                  |
| `MailSettings__Password`           | Senha para autenticação SMTP                                            |
| `COMBINATION_STRING_FOR_ACCESSCODE`  | String para geração de código de acesso                               |
| `MINIO_SETTINGS__ENDPOINT`  | Endpoint em que o minio se comunica                                            |
| `MINIO_SETTINGS__DOMAIN`  | Dominio público a ser usado em ambiente de prod                                  |
| `MINIO_SETTINGS__ACCESS_KEY`  | Usuário de acesso do minio                                                   |
| `MINIO_SETTINGS__SECRET_KEY`  | Senha do usuário de acesso do minio                                          |
| `MINIO_SETTINGS__BUCKET_NAME`  | Nome do bucket que o minio usa para armazenar os objects                    |
| `MINIO_ROOT_USER`  | Usuário de acesso do minio                                                              |
| `MINIO_ROOT_PASSWORD`  | Senha do usuário de acesso do minio                                                 |
| `PORT_MACHINE_API_MINIO`  | Porta da api do minio                                                            |
| `PORT_MACHINE_WEB_MINIO`  | Porta da interface web do minio                                                  |
| `PORT_MACHINE_PROMETHEUS`  | Porta da interface web do prometheus                                            |
| `PORT_MACHINE_LOKI`  | Porta do loki                                                                         |
| `CORS_SETTINGS__URL_FRONT`  | Url para o cors                                                                |
| `MINIO_BROWSER_REDIRECT_URL`  | Url que indica qual o servidor do minio o ws vai ser redirecionado           |
| `MINIO_SERVER_URL`  | Url que indica qual o servidor do minio a api dele usa                                 |
| `PORT_MACHINE_GRAFANA`  | Porta da interface web do grafana                                                  |
| `PORT_FRONTEND_TEMPO`  | Porta do frontend para o grafana conectar                                           |
| `PORT_SEND_TRACES_TEMPO`  | Porta para enviar os traces                                                      |
| `HOME_PATH`  | Caminho para do seu projeto. Usado para o prometheus e o tempo acharem os arquivos de config  |
| `URL_TEMPO`  | Url para o backend enviar os traces                                                           |
| `URL_LOKI`  | Url para o backend enviar os logs                                                              |


## ⚙️ Configuração do Docker Compose Para Ambiente de Testes

No arquivo `docker-compose-development.yml`, os quatros serviços principais são definidos:

```yaml
version: "3.8"

services:
  backend:
    build:
      context: ./backend
    container_name: gestao-backend
    ports:
      - "${PORT_MACHINE_BACKEND}:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=${DEFAULTCONNECTION}
      - JWT_SETTINGS__TOKEN_KEY=${TOKEN_KEY}
      - JWT_SETTINGS__ACCESSTOKEN_EXPIRATION_TIME=${ACCESSTOKEN_EXPIRATION_TIME}
      - MailSettings__Host=${MAILSETTINGS_HOST}
      - MailSettings__Port=${MAILSETTINGS_PORT}
      - MailSettings__Name=${MAILSETTINGS_NAME}
      - MailSettings__EmailId=${MAILSETTINGS_EMAILID}
      - MailSettings__UserName=${MAILSETTINGS_USERNAME}
      - MailSettings__Password=${MAILSETTINGS_PASSWORD}
      - COMBINATION_STRING_FOR_ACCESSCODE=${COMBINATION_STRING_FOR_ACCESSCODE}
      - MINIO_SETTINGS__ENDPOINT=${MINIO_ENDPOINT}
      - MINIO_SETTINGS__DOMAIN=${MINIO_DOMAIN}
      - MINIO_SETTINGS__ACCESS_KEY=${MINIO_ACCESS_KEY}
      - MINIO_SETTINGS__SECRET_KEY=${MINIO_SECRET_KEY}
      - MINIO_SETTINGS__BUCKET_NAME=${MINIO_BUCKET_NAME}
      - CORS_SETTINGS__URL_FRONT=${CORS_SETTINGS_URL_FRONT}
      - URL_TEMPO=${URL_TEMPO}
      - URL_LOKI=${URL_LOKI}
    restart: unless-stopped
    networks:
      - front_net
      - back_net
      - observability-net
    depends_on:
      postgres:
        condition: service_healthy
      minio:
        condition: service_started

  frontend:
    build:
      context: ./frontend
    container_name: gestao-frontend
    ports:
      - "${PORT_MACHINE_FRONTEND}:3000"
    environment:
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
    restart: unless-stopped
    depends_on:
      - backend
    networks:
      - front_net
      - management-net

  postgres:
    image: postgres:15
    container_name: gestao-postgres
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "${PORT_MACHINE_POSTGRES}:5432"
    restart: unless-stopped
    networks:
      - back_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  minio:
    image: minio/minio
    container_name: gestao-minio
    ports:
      - "${PORT_MACHINE_API_MINIO}:9000"
      - "${PORT_MACHINE_WEB_MINIO}:9001"
    volumes:
      - minio_data:/data
    environment:
      - MINIO_ROOT_USER=${MINIO_USER}
      - MINIO_ROOT_PASSWORD=${MINIO_PASSWORD}
      - MINIO_BROWSER_REDIRECT_URL=${MINIO_REDIRECT}
      - MINIO_SERVER_URL=${MINIO_DOMAIN}
    command: server /data --console-address ":9001"
    restart: unless-stopped
    networks:
      - back_net
      - observability-net
      - management-net

volumes:
  postgres_data:
  minio_data:

networks:
  front_net:
  back_net:
  observability-net:
    external: true
  management-net:
    external: true
```

## ⚙️ Configuração do Docker Compose Para Ambiente de Produção

No arquivo `docker-compose-prod.yml`, os quatros serviços principais são definidos:

```yaml
version: "3.8"

services:
  backend:
    image: ghcr.io/ifpebj-ti/gestaotccs-backend:latest
    container_name: gestao-backend
    ports:
      - "${PORT_MACHINE_BACKEND}:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__DefaultConnection=${DEFAULTCONNECTION}
      - JWT_SETTINGS__TOKEN_KEY=${TOKEN_KEY}
      - JWT_SETTINGS__ACCESSTOKEN_EXPIRATION_TIME=${ACCESSTOKEN_EXPIRATION_TIME}
      - MailSettings__Host=${MAILSETTINGS_HOST}
      - MailSettings__Port=${MAILSETTINGS_PORT}
      - MailSettings__Name=${MAILSETTINGS_NAME}
      - MailSettings__EmailId=${MAILSETTINGS_EMAILID}
      - MailSettings__UserName=${MAILSETTINGS_USERNAME}
      - MailSettings__Password=${MAILSETTINGS_PASSWORD}
      - COMBINATION_STRING_FOR_ACCESSCODE=${COMBINATION_STRING_FOR_ACCESSCODE}
      - MINIO_SETTINGS__ENDPOINT=${MINIO_ENDPOINT}
      - MINIO_SETTINGS__DOMAIN=${MINIO_DOMAIN}
      - MINIO_SETTINGS__ACCESS_KEY=${MINIO_ACCESS_KEY}
      - MINIO_SETTINGS__SECRET_KEY=${MINIO_SECRET_KEY}
      - MINIO_SETTINGS__BUCKET_NAME=${MINIO_BUCKET_NAME}
      - CORS_SETTINGS__URL_FRONT=${CORS_SETTINGS_URL_FRONT}
      - URL_TEMPO=${URL_TEMPO}
      - URL_LOKI=${URL_LOKI}
    restart: unless-stopped
    networks:
      - front_net
      - back_net
      - observability-net
      - management-net
    depends_on:
      postgres:
        condition: service_healthy

  frontend:
    image: ghcr.io/ifpebj-ti/gestaotccs-frontend:latest
    container_name: gestao-frontend
    ports:
      - "${PORT_MACHINE_FRONTEND}:3000"
    environment:
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
    restart: unless-stopped
    depends_on:
      - backend
    networks:
      - front_net
      - management-net

  postgres:
    image: postgres:15
    container_name: gestao-postgres
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "${PORT_MACHINE_POSTGRES}:5432"
    restart: unless-stopped
    networks:
      - back_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  minio:
    image: minio/minio
    container_name: gestao-minio
    ports:
      - "${PORT_MACHINE_API_MINIO}:9000"
      - "${PORT_MACHINE_WEB_MINIO}:9001"
    volumes:
      - minio_data:/data
    environment:
      - MINIO_ROOT_USER=${MINIO_USER}
      - MINIO_ROOT_PASSWORD=${MINIO_PASSWORD}
      - MINIO_BROWSER_REDIRECT_URL=${MINIO_REDIRECT}
      - MINIO_SERVER_URL=${MINIO_DOMAIN}
    command: server /data --console-address ":9001"
    restart: unless-stopped
    networks:
      - back_net
      - observability-net
      - management-net

volumes:
  postgres_data:
  minio_data:

networks:
  front_net:
  back_net:
  observability-net:
    external: true
  management-net:
    external: true
```
## ⚙️ Configuração do Docker Compose Para stack de Observabilidade

No arquivo `docker-compose-observability.yml`, os quatros serviços principais são definidos:

```yaml
version: "3.8"

services:
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    volumes:
      - ${HOME_PATH}/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "${PORT_MACHINE_PROMETHEUS}:9090"
    networks:
      - observability-net
    restart: unless-stopped

  loki:
    image: grafana/loki
    container_name: loki
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "${PORT_MACHINE_LOKI}:3100"
    networks:
      - observability-net
    restart: unless-stopped

  tempo:
    image: grafana/tempo:latest
    container_name: tempo
    command: [ "-config.file=/etc/tempo.yaml" ]
    ports:
      - "${PORT_FRONTEND_TEMPO}:3200"
      - "${PORT_SEND_TRACES_TEMPO}:4318"
    volumes:
      - ${HOME_PATH}/tempo/tempo-config.yaml:/etc/tempo.yaml
      - tempo_data:/var/tempo
    networks:
      - observability-net
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:3200/ready"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "${PORT_MACHINE_GRAFANA}:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
      - loki
    networks:
      - observability-net
      - management-net
    restart: unless-stopped

volumes:
  grafana_data:
  tempo_data:

networks:
  observability-net:
    external: true
  management-net:
    external: true
```

## ⚙️ Configuração do Docker Compose Para Stack de Gerenciamento

No arquivo `docker-compose-management.yml`, o serviço do Portainer é definido:
```yaml

version: '3.8'

services:
  portainer:
    image: portainer/portainer-ee:latest # Usando a business edition do Portainer
    container_name: portainer
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "9443:9443" # Interface web HTTPS do Portainer
      - "8000:8000" # Agente do Portainer
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    networks:
      - management-net

networks:
  management-net:
    name: management-net

volumes:
  portainer_data:

```

## ⚙️ Configuração do Docker Compose Para Stack do NPM

No arquivo `docker-compose-npm.yml`, o serviço do Ngnix Proxy Manager é definido:
```yaml

version: '3.8'

services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    restart: unless-stopped
    ports:
      - "80:80" # Tráfego HTTP público
      - "443:443" # Tráfego HTTPS público
      - "81:81" # Interface de administração do NPM
    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt
    networks:
      - management-net

networks:
  management-net:
    external: true

volumes:
  npm_data:
  npm_letsencrypt:

```

⚠**Obs.:** Antes de rodar o docker compose, precisamos criar uma rede que vai servir para a comunicação entre a stack de observabilidade e da aplicação
```bash

docker network create observability-net

```

## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, para executar a aplicação com docker:

```bash
docker compose --env-file .env -f docker-compose-development.yml up --build
```
Para parar a aplicação com docker:

```bash
docker compose --env-file .env -f docker-compose-development.yml down
```

Para rodar a stack de observabilidade:

```bash
docker compose --env-file .env -f docker-compose-observability.yml up
```
Para parar a stack de observabilidade:

```bash
docker compose --env-file .env -f docker-compose-observability.yml down
```

Para rodar o ambiente de produção da aplicação:

```bash
docker compose --env-file .env -f docker-compose-prod.yml up
```
Para parar o ambiente de produção da aplicação:

```bash
docker compose --env-file .env -f docker-compose-prod.yml down
```

Para rodar a stack de gerenciamento:

```bash
docker compose -f docker-compose-management.yml up
```
Para parar a stack de gerenciamento:

```bash
docker compose -f docker-compose-management.yml down
```

Para rodar a stack do NPM:

```bash
docker compose -f docker-compose-npm.yml up
```
Para parar a stack do NPM:

```bash
docker compose -f docker-compose-npm.yml down
```

⚠**Obs.:** Caso deseje rodar o `docker-compose-prod.yml` — que, ao invés de realizar o build da imagem Docker localmente via Dockerfile, busca as imagens diretamente do GitHub Container Registry (GHCR) — é imprescindível que você realize o login no GHCR antes, pois as imagens podem ser privadas.

Para realizar o login, execute o seguinte comando no terminal:

```
echo <SEU_TOKEN> | docker login ghcr.io -u <SEU_USUARIO_GITHUB> --password-stdin
```
Substitua:

* <SEU_TOKEN> por um Personal Access Token (PAT), que você pode criar [aqui](https://github.com/settings/tokens) com os escopos write:packages, read:packages e repo)
* <SEU_USUARIO_GITHUB> pelo seu nome de usuário do GitHub (por exemplo: seunome)

Se funcionar corretamente, você verá:
```
Login Succeeded
```

Após isso, pode rodar o comando do docker compose listado acima.

## ⚙️ Configuração do minio

### 1. Setup Inicial

Com os containers em execução, é necessário realizar a configuração inicial do bucket e dos templates:

1. Acesse o painel do MinIO em: `http://localhost:9001`.
2. Faça login utilizando as credenciais definidas no seu `.env` (`MINIO_ROOT_USER` e `MINIO_ROOT_PASSWORD`).
3. Crie um novo **Bucket**.
    
    > ⚠️ Importante: O nome do bucket deve ser exatamente o mesmo definido na variável de ambiente MINIO_SETTINGS__BUCKET_NAME.
    > 
4. Faça o download e extraia o arquivo de templates: [templates.zip](https://github.com/user-attachments/files/23655914/templates.zip).
5. Realize o upload da pasta extraída para a raiz do bucket criado.

---

### 2. Organização Automática de Arquivos

O sistema gerencia a criação de diretórios e arquivos dentro do MinIO conforme o uso. Entenda a estrutura abaixo:

### 📂 Diretório `signatures` (Documentos Assinados)

Após o envio de um documento assinado, o sistema cria automaticamente o diretório `signatures`. A estrutura interna varia dependendo do tipo de assinatura requerida:

- **Assinatura Individual (Orientando ou Orientador):**`signatures/{ano}/{nome_tcc}/{nome_usuario}/{hash_nome_documento}`
- **Assinatura em Grupo (Todos os orientandos):**`signatures/{ano}/{nome_tcc}/Documento_Compartilhado/{hash_nome_documento}`

### 📂 Diretório `filled` (Documentos Preenchidos)

Este diretório é utilizado para armazenar versões temporárias de documentos gerados pelo sistema.

- **Geração Automática:** Na primeira vez que um documento é buscado ou está prestes a ser assinado, o sistema preenche o template automaticamente e salva uma cópia neste diretório.
- **Redundância:** Toda vez que a busca de um documento é realizada pela primeira vez (em uma nova sessão ou contexto), um novo arquivo preenchido é gerado.
- **Rotina de Limpeza (Cleanup):** Para evitar o acúmulo de arquivos desnecessários (lixo digital), existe uma **rotina diária** (Job) que verifica este diretório e exclui documentos antigos que não estão mais em uso.

Pronto, minio configurado.

## ⚙️ Dashboards Grafana
[Metricas](https://github.com/user-attachments/files/22673854/Metrics.-.Gestao.backend-1759463777029.json)
[Logs](https://github.com/user-attachments/files/22673858/Logs.-.Gestao.backend-1759463792194.json)


## 🔔 Usuário de teste

Ao rodar o backend e o banco pela primeira vez, as seeds e as migrations vão executar. Nisso, configuramos um usuário que podemos usar para (e apenas para) Logar e cadastrar os outros usuários que poderam acessar a plataforma (Admins, Supervisores, Coordenadores, Docentes).
E-mail: dev-test@ifpe.edu.br
Senha: Senha@123
Obs: Caso acesse o banco, perceberá que a senha é um hash. Não se assuste, é isso mesmo. Usamos o bcrypt mas a senha continua sendo a mesma.

## 🔔 Links dashboards do grafana
[Metrics](https://grafana.com/grafana/dashboards/20568-opentelemetry-dotnet-webapi)
[Logs](https://grafana.com/grafana/dashboards/13639-logs-app)


## ☑ Conclusão
Após a conclusão, os serviços estarão disponíveis em:

- 🌐 Frontend: `http://localhost:3000`
- 🧠 API: `http://localhost:8080/api/(endpoints)`
- 📄 Swagger/OpenAPI (se estiver em ambiente de desenvolvimento): `http://localhost:8080/swagger/index.html`