# Guia de Execução, Configuração, Deploy e Operação

Este documento estabelece o procedimento técnico padronizado para configuração, execução, validação e operação do ecossistema do sistema **Gradusflow (Gestão de TCCs)**. A infraestrutura é integralmente conteinerizada e contempla Frontend (Next.js), Backend (ASP.NET Core Web API), Banco de Dados Relacional (PostgreSQL), Serviço de Armazenamento de Objetos S3 (MinIO), Emulador SMTP (Mailpit), Pilha de Observabilidade (Prometheus, Grafana, Loki e Tempo), Gerenciador de Containers (Portainer) e Proxy Reverso com terminação TLS (Nginx Proxy Manager).

---

## 1. Pré-requisitos do Sistema

Para a correta execução dos serviços em ambiente local ou servidor IaaS, faz-se necessária a presença prévia das seguintes ferramentas no sistema operacional hospedeiro:

- **Docker Engine**: Versão 24.0.0 ou superior (ou Docker Desktop atualizado)
- **Docker Compose**: Plugin v2.20.0 ou superior
- **Git**: Versão 2.40 ou superior
- *(Opcional para build local fora de container)*: .NET SDK 8.0 e Node.js 24 LTS

---

## 2. Estrutura do Repositório (Monorepo)

O projeto adota arquitetura de monorepo estruturada da seguinte forma:

```plaintext
gestao-tccs/
├── backend/
│   ├── Dockerfile
│   ├── gestaotcc.WebApi/
│   ├── gestaotcc.Application/
│   ├── gestaotcc.Domain/
│   ├── gestaotcc.Infra/
│   └── gestaotcc.Test/
├── frontend/
│   ├── Dockerfile
│   ├── src/
│   └── public/
├── prometheus/
│   └── prometheus.yml
├── promtail/
│   └── promtail-config.yml
├── tempo/
│   └── tempo-config.yaml
├── .env.example
├── docker-compose-development.yml
├── docker-compose-prod.yml
├── docker-compose-observability.yml
├── docker-compose-management.yml
└── docker-compose-npm.yml
```

---

## 3. Especificação dos Dockerfiles

### 3.1 Frontend (`frontend/Dockerfile`)
Implementa build multi-stage utilizando `node:24-alpine` para geração do bundle de produção do Next.js e uma camada enxuta de execução:

```dockerfile
# Etapa 1: Build da aplicação
FROM node:24-alpine AS builder

ARG NEXT_PUBLIC_APP_VERSION
ENV NEXT_PUBLIC_APP_VERSION=$NEXT_PUBLIC_APP_VERSION

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . ./
RUN npm run build

# Etapa 2: Execução em produção
FROM node:24-alpine AS runner

WORKDIR /app

COPY --from=builder /app/package.json ./
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/node_modules ./node_modules

CMD ["npm", "start"]
```

### 3.2 Backend (`backend/Dockerfile`)
Utiliza o SDK do .NET 8 para compilação e restauração de pacotes, e a imagem mínima `aspnet:8.0-alpine` para o runtime final, reduzindo a superfície de ataque conforme diretrizes DevSecOps:

```dockerfile
# Etapa de compilação
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

COPY ./gestaotcc.sln ./
COPY ./gestaotcc.WebApi/gestaotcc.WebApi.csproj ./gestaotcc.WebApi/
COPY ./gestaotcc.Application/gestaotcc.Application.csproj ./gestaotcc.Application/
COPY ./gestaotcc.Domain/gestaotcc.Domain.csproj ./gestaotcc.Domain/
COPY ./gestaotcc.Infra/gestaotcc.Infra.csproj ./gestaotcc.Infra/
COPY ./gestaotcc.Test/gestaotcc.Test.csproj ./gestaotcc.Test/

RUN dotnet restore

COPY . .
RUN dotnet publish ./gestaotcc.WebApi/gestaotcc.WebApi.csproj -c Release -o /app/out

# Etapa de runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine
WORKDIR /app

COPY --from=build /app/out .
COPY ./gestaotcc.WebApi/Templates ./Templates

ENTRYPOINT ["dotnet", "gestaotcc.WebApi.dll"]
```

---

## 4. Variáveis de Ambiente

As configurações de todos os serviços são centralizadas no arquivo `.env`. Para inicializar as configurações com os valores padrão de teste, execute:

```bash
cp .env.example .env
```

### Detalhamento das Variáveis de Configuração

| Categoria | Variável | Descrição Técnica | Valor Padrão |
| :--- | :--- | :--- | :--- |
| **Banco de Dados** | `POSTGRES_USER` | Usuário administrador do banco | `admin` |
| | `POSTGRES_PASSWORD` | Senha de autenticação do PostgreSQL | `password` |
| | `POSTGRES_DB` | Nome da base de dados relacional | `gestao_db` |
| | `PORT_MACHINE_POSTGRES` | Porta TCP exposta no host para o PostgreSQL | `5432` |
| | `DEFAULTCONNECTION` | String de conexão utilizada pelo EF Core | `Host=postgres;Port=5432;Database=gestao_db;Username=admin;Password=password;` |
| **Backend API** | `PORT_MACHINE_BACKEND` | Porta TCP do serviço da API no host | `8080` |
| | `TOKEN_KEY` | Chave de assinatura criptográfica HMAC dos JWTs | `GestaoTCCs2024SecretKeyForJWT123456` |
| | `ACCESSTOKEN_EXPIRATION_TIME` | Tempo de expiração do token de sessão em horas | `8` |
| | `COMBINATION_STRING_FOR_ACCESSCODE` | Chave secreta de entropia para geração de códigos OTP | `combination` |
| | `CORS_SETTINGS_URL_FRONT` | Origem autorizada na política de CORS | `http://localhost:3000` |
| **Serviço SMTP** | `MAILSETTINGS_HOST` | Host do servidor SMTP (usar `mailpit` em dev) | `mailpit` |
| | `MAILSETTINGS_PORT` | Porta de submissão SMTP | `1025` |
| | `MAILSETTINGS_NAME` | Nome do remetente das mensagens | `Gestão TCC` |
| | `MAILSETTINGS_EMAILID` | Endereço de e-mail institucional do remetente | `nao-responda@ifpe.edu.br` |
| | `MAILSETTINGS_USERNAME` | Usuário de autenticação SMTP | `admin` |
| | `MAILSETTINGS_PASSWORD` | Senha de autenticação SMTP | `password` |
| **Storage S3 (MinIO)** | `MINIO_ENDPOINT` | Host e porta da API interna S3 | `minio:9000` |
| | `MINIO_DOMAIN` | URL pública de resolução do MinIO | `http://localhost:9000` |
| | `MINIO_USER` | Usuário raiz do MinIO | `admin` |
| | `MINIO_PASSWORD` | Senha raiz do MinIO | `password` |
| | `MINIO_BUCKET_NAME` | Nome do bucket para arquivos e termos de TCC | `document-tccs` |
| | `MINIO_REDIRECT` | URL de redirecionamento da console web | `http://localhost:9001` |
| | `PORT_MACHINE_API_MINIO` | Porta da API S3 exposta no host | `9000` |
| | `PORT_MACHINE_WEB_MINIO` | Porta da interface web exposta no host | `9001` |
| **Frontend** | `PORT_MACHINE_FRONTEND` | Porta da interface Next.js no host | `3000` |
| | `NEXT_PUBLIC_API_URL` | Endpoint da API consumido pelo navegador | `http://localhost:8080/api` |
| **Observabilidade** | `PORT_MACHINE_GRAFANA` | Porta da interface do Grafana | `3001` |
| | `PORT_MACHINE_LOKI` | Porta da API de logs do Loki | `3100` |
| | `PORT_MACHINE_PROMETHEUS` | Porta de métricas do Prometheus | `9090` |
| | `PORT_FRONTEND_TEMPO` | Porta de consulta de traces do Tempo | `3200` |
| | `PORT_SEND_TRACES_TEMPO` | Porta de ingestão OTLP (gRPC/HTTP) | `4318` |
| | `URL_TEMPO` | URL de envio de telemetria da API | `http://tempo:4318/v1/traces` |
| | `URL_LOKI` | URL de envio de logs estruturados | `http://loki:3100` |
| | `HOME_PATH` | Caminho do projeto no host para mapeamento | `.` |

---

## 5. Execução em Ambiente de Avaliação / Desenvolvimento

### 5.1 Inicialização das Redes Compartilhadas
Execute uma única vez antes de subir a stack para configurar os barramentos de rede isolados:

```bash
docker network create observability-net
docker network create management-net
```

### 5.2 Subida dos Serviços Principais
Para inicializar os containers com compilação local, execute:

```bash
docker compose --env-file .env -f docker-compose-development.yml up --build -d
```

### 5.3 Encerramento dos Serviços
Para parar a execução mantendo o estado do banco e dos arquivos:

```bash
docker compose --env-file .env -f docker-compose-development.yml down
```

---

## 6. População do Ambiente e Dados Iniciais (Seeds)

### 6.1 Execução Automática de Migrations
Ao iniciar o container do backend, o Entity Framework Core aplica automaticamente todas as migrações estruturais do banco de dados e executa a classe de inicialização de dados (`DbInitializer.cs`), populando tabelas de domínio, tipos de documentos e perfis institucionais.

### 6.2 Credenciais de Acesso Pré-Configuradas

Para fins de avaliação, o sistema disponibiliza contas de teste pré-populadas:

| Perfil de Acesso | E-mail Institucional | Senha Padrão | Escopo de Acesso |
| :--- | :--- | :--- | :--- |
| **Administrador / Suporte** | `dev-test@ifpe.edu.br` | `senha123` | Acesso total ao painel administrativo e gestão de usuários. |
| **Docente (Orientador)** | `orientador@ifpe.edu.br` | `senha123` | Recepção, avaliação e aprovação de propostas de TCC. |

*Nota técnica*: Todas as senhas trafegam por hashing seguro via BCrypt na camada de persistência.

### 6.3 Fluxo de Primeiro Acesso do Discente
1. Na tela de autenticação (`/login`), selecionar a opção **"Primeiro Acesso"**.
2. Informar um e-mail com domínio institucional `@discente.ifpe.edu.br`.
3. Acessar a interface do **Mailpit** em `http://localhost:8025` para capturar o código de validação OTP de 6 dígitos gerado pelo sistema.
4. Preencher o código recebido, definir a senha de acesso e concluir o cadastro. O sistema efetua o login automático e apresenta o formulário de submissão de proposta de TCC.

### 6.4 Configuração do Repositório de Documentos (MinIO)
1. Acessar a console web do MinIO em `http://localhost:9001` com usuário `admin` e senha `password`.
2. Confirmar a existência do bucket `document-tccs` (ou criá-lo com este identificador exato).
3. Efetuar o upload da pasta de templates extraída de [templates.zip](https://github.com/user-attachments/files/23655914/templates.zip) para a raiz do bucket.

---

## 7. Verificação de Integridade e Smoke Tests

### 7.1 Mapeamento das Portas e Interfaces Web

| Serviço | URL de Acesso | Descrição |
| :--- | :--- | :--- |
| **Aplicação Web (Frontend)** | `http://localhost:3000` | Interface gráfica do usuário. |
| **API REST / Swagger UI** | `http://localhost:8080/swagger` | Documentação OpenAPI interativa. |
| **Servidor SMTP (Mailpit)** | `http://localhost:8025` | Caixa de entrada de e-mails em desenvolvimento. |
| **Storage S3 (MinIO Console)** | `http://localhost:9001` | Gestor de buckets e documentos gerados. |
| **Painel de Métricas (Grafana)** | `http://localhost:3001` | Dashboards de performance e logs. |

### 7.2 Comandos de Validação Rápida via Terminal

1. **Checagem do estado dos containers:**
   ```bash
   docker compose -f docker-compose-development.yml ps
   ```
   *Critério de aceite: todos os serviços devem constar com status `Up` ou `Up (healthy)`.*

2. **Teste de conectividade HTTP (Frontend e Backend):**
   ```bash
   curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:8080/swagger/index.html
   curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:3000
   curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:8025
   ```
   *Critério de aceite: retorno do código de status `200` para todos os endpoints.*

3. **Teste de autenticação na API (Docente):**
   ```bash
   curl.exe -s -X POST http://localhost:8080/api/Auth/login \
     -H "Content-Type: application/json" \
     -d "{\"email\":\"orientador@ifpe.edu.br\",\"password\":\"senha123\"}"
   ```
   *Critério de aceite: payload JSON contendo `accessToken` válido e identificador de perfil `ADVISOR`.*

4. **Execução da suíte de testes automatizados do Backend:**
   ```bash
   dotnet test backend/gestaotcc.Test/gestaotcc.Test.csproj
   ```
   *Critério de aceite: 141 testes unitários aprovados (0 falhas).*

---

## 8. Monitoramento e Inspeção de Logs

### 8.1 Visualização via Docker CLI
Para visualização contínua do fluxo de saída de todos os serviços:
```bash
docker compose -f docker-compose-development.yml logs -f
```

Para filtrar exclusivamente os registros de uma camada:
```bash
docker compose -f docker-compose-development.yml logs -f backend
docker compose -f docker-compose-development.yml logs -f frontend
docker compose -f docker-compose-development.yml logs -f postgres
```

### 8.2 Visualização Centralizada via Loki
Com a stack de observabilidade ativa (`docker-compose-observability.yml`), acesse o Grafana em `http://localhost:3001`, selecione a fonte de dados Loki e consulte registros com filtros como `{container_name="gestao-backend"}`.

---

## 9. Reinicialização e Recompilação de Serviços

### 9.1 Reinicialização sem Interrupção do Banco
```bash
docker compose -f docker-compose-development.yml restart backend
docker compose -f docker-compose-development.yml restart frontend
```

### 9.2 Recompilação a Quente de um Módulo Específico
Caso ocorra alteração de código que demande novo build sem afetar os dados em execução:
```bash
docker compose -f docker-compose-development.yml up -d --no-deps --build backend
```

---

## 10. Pipeline de CI/CD e Procedimento de Deploy

### 10.1 Esteira Automatizada (GitHub Actions)
O fluxo de publicação e deploy contínuo opera sob a branch `main` por meio dos workflows `.github/workflows/production-back.yml` e `.github/workflows/production-front.yml`:

1. **Versionamento Semântico**: Avaliação automática do template de PR (`novo-marco`, `nova-feature-refactor`, `bug-fix`) com emissão de tag SemVer (`vX.Y.Z`).
2. **Auditoria de Vulnerabilidades (Trivy)**: Varredura de segurança na imagem gerada, interrompendo a esteira caso existam vulnerabilidades classificadas como `CRITICAL`.
3. **Publicação no GitHub Container Registry (GHCR)**: Envio das imagens identificadas para o repositório oficial da organização.
4. **Acionamento do Webhook do Portainer**: Disparo HTTP automatizado para a VM de produção atualizando os containers em execução sem downtime.
5. **Geração da Release**: Criação da release no GitHub consolidando o changelog dos itens fechados.

### 10.2 Deploy Manual em Servidor de Produção
Para efetuar a implantação direta na instância IaaS:

```bash
# 1. Obter os arquivos de release
cd /opt/gestao-tccs && git pull origin main

# 2. Autenticação no GHCR
echo $GITHUB_PAT | docker login ghcr.io -u $GITHUB_USER --password-stdin

# 3. Pull das imagens de release e subida da stack
docker compose --env-file .env -f docker-compose-prod.yml pull
docker compose --env-file .env -f docker-compose-prod.yml up -d --remove-orphans
```

---

## 11. Procedimento de Rollback

### 11.1 Rollback de Versão de Imagem
Caso uma atualização introduza regressão crítica em produção:
1. No arquivo `docker-compose-prod.yml`, substitua a tag `:latest` pela tag da versão anterior estável conhecida (exemplo: `ghcr.io/ifpebj-ti/gestaotccs-backend:v2.9.3`).
2. Aplique a reimplantação imediata:
   ```bash
   docker compose --env-file .env -f docker-compose-prod.yml up -d
   ```
*(O procedimento correspondente pode ser executado via interface gráfica do Portainer na seção de edição da Stack).*

### 11.2 Rollback Estrutural de Banco de Dados
Caso seja necessário reverter uma alteração de esquema no PostgreSQL:
```bash
dotnet ef database update <NomeDaMigrationAnterior> \
  --project backend/gestaotcc.Infra \
  --startup-project backend/gestaotcc.WebApi
```

---

## 12. Resolução de Problemas Comuns (Troubleshooting)

### 12.1 Falha: `network observability-net not found`
- **Causa**: Inicialização do compose sem a criação prévia das redes de barramento externo.
- **Resolução**: Executar `docker network create observability-net` e `docker network create management-net`.

### 12.2 Conflito de Porta em Execução (`bind: address already in use`)
- **Causa**: Presença de processos locais ocupando portas padrão (ex: PostgreSQL local na porta 5432).
- **Resolução**: Alterar o mapeamento de porta externa no arquivo `.env` (ex: `PORT_MACHINE_POSTGRES=5433`) ou finalizar o processo hospedeiro em conflito.

### 12.3 Código de E-mail de Primeiro Acesso Não Recebido
- **Causa**: Tentativa de disparo para servidor SMTP externo em ambiente de desenvolvimento.
- **Resolução**: Garantir que `MAILSETTINGS_HOST` esteja configurado com o valor `mailpit` no `.env`. As mensagens ficam acessíveis em `http://localhost:8025`.

### 12.4 Reinicialização Completa da Base de Dados Local
- **Resolução**: Para redefinir o banco a partir do estado zero de seeds e migrações:
  ```bash
  docker compose -f docker-compose-development.yml down -v
  docker compose --env-file .env -f docker-compose-development.yml up -d --build
  ```
  *Aviso: O modificador `-v` elimina de forma irreversível os volumes persistentes locais.*
```