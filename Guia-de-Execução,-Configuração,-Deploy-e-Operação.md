# Guia de Execução, Configuração, Deploy e Operação

Este documento estabelece o procedimento técnico padronizado para configuração, execução, validação e operação do ecossistema do sistema **Gradusflow (Gestão de TCCs)**. A infraestrutura é integralmente conteinerizada e contempla Frontend (Next.js), Backend (ASP.NET Core Web API), Banco de Dados Relacional (PostgreSQL), Serviço de Armazenamento de Objetos S3 (MinIO), Emulador SMTP (Mailpit), Pilha de Observabilidade (Prometheus, Grafana, Loki e Tempo), Gerenciador de Containers (Portainer) e Proxy Reverso com terminação TLS (Nginx Proxy Manager).

---

## 1. Pré-requisitos do Sistema

Para a correta execução dos serviços em ambiente local ou servidor IaaS, faz-se necessária a presença prévia das seguintes ferramentas no sistema operacional hospedeiro:

* **Git:** Versão 2.40 ou superior
* **Docker Engine:** Versão 24.0.0 ou superior (ou Docker Desktop atualizado e em execução)
* **Docker Compose:** Plugin v2.20.0 ou superior
* *(Opcional para build local fora de container):* .NET SDK 8.0 e Node.js 24 LTS

---

## 2. Estrutura do Repositório (Monorepo)

O projeto adota arquitetura de monorepo estruturada da seguinte forma:

```text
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

## 4. Execução em Ambiente de Avaliação / Desenvolvimento Local

Siga o passo a passo sequencial abaixo para compilar e inicializar todos os serviços localmente:

### 4.1 Clonar o Repositório
Abra o terminal e execute:
```bash
git clone https://github.com/ifpebj-ti/gestao-tccs.git
cd gestao-tccs
```

### 4.2 Configuração das Variáveis de Ambiente (.env)
Crie o seu arquivo de configuração `.env` a partir do modelo de exemplo:

* **Linux / macOS / Git Bash:**
  ```bash
  cp .env.example .env
  ```
* **Windows (PowerShell / Prompt de Comando):**
  ```powershell
  copy .env.example .env
  ```

Abaixo está o detalhamento técnico de todas as variáveis, organizadas exatamente na ordem do arquivo `.env`:

| Grupo | Variável | Descrição Técnica | Valor Padrão |
| :--- | :--- | :--- | :--- |
| **Banco Environments** | `POSTGRES_USER` | Usuário administrador do banco PostgreSQL | `admin` |
| | `POSTGRES_PASSWORD` | Senha de autenticação do PostgreSQL | `password` |
| | `POSTGRES_DB` | Nome da base de dados relacional | `gestao_db` |
| | `PORT_MACHINE_POSTGRES` | Porta TCP exposta no host para o PostgreSQL | `5432` |
| | `DEFAULTCONNECTION` | String de conexão utilizada pelo EF Core | `Host=postgres;Port=5432;Database=gestao_db;Username=admin;Password=password;` |
| **Backend Environments** | `TOKEN_KEY` | Chave de assinatura criptográfica HMAC dos JWTs | `GestaoTCCs2024SecretKeyForJWT123456` |
| | `ACCESSTOKEN_EXPIRATION_TIME` | Tempo de expiração do token de sessão em horas | `8` |
| | `MAILSETTINGS_HOST` | Host do servidor SMTP (`mailpit` para desenvolvimento local) | `mailpit` |
| | `MAILSETTINGS_PORT` | Porta de submissão SMTP (porta interna do Mailpit) | `1025` |
| | `MAILSETTINGS_NAME` | Nome do remetente das mensagens | `Gestão Tcc` |
| | `MAILSETTINGS_EMAILID` | Endereço de e-mail do remetente | `nao-responda@ifpe.edu.br` |
| | `MAILSETTINGS_USERNAME` | Usuário de autenticação SMTP | `admin` |
| | `MAILSETTINGS_PASSWORD` | Senha de autenticação SMTP | `password` |
| | `COMBINATION_STRING_FOR_ACCESSCODE` | Chave secreta de entropia para códigos OTP | `combination` |
| | `MINIO_ENDPOINT` | Host e porta da API interna do S3 | `minio:9000` |
| | `MINIO_DOMAIN` | URL pública de resolução do MinIO | `http://localhost:9000` |
| | `MINIO_ACCESS_KEY` | Chave de acesso S3 para a API | `admin` |
| | `MINIO_SECRET_KEY` | Chave secreta S3 para a API | `password` |
| | `MINIO_BUCKET_NAME` | Nome do bucket para arquivos e termos de TCC | `document-tccs-example` |
| | `PORT_MACHINE_BACKEND` | Porta TCP do serviço da API exposta no host | `8080` |
| | `CORS_SETTINGS_URL_FRONT` | Origem autorizada na política de CORS | `http://localhost:3000` |
| | `URL_TEMPO` | URL de envio de telemetria da API | `http://localhost:4318/v1/traces` |
| | `URL_LOKI` | URL de envio de logs estruturados | `http://localhost:3100` |
| **Frontend Environments** | `NEXT_PUBLIC_API_URL` | Endpoint da API consumido pelo navegador | `http://localhost:8080/api` |
| | `PORT_MACHINE_FRONTEND` | Porta da interface Next.js no host | `3000` |
| **Observabilidade Environments** | `PORT_MACHINE_GRAFANA` | Porta da interface do Grafana | `3001` |
| | `PORT_MACHINE_LOKI` | Porta da API de logs do Loki | `3100` |
| | `PORT_MACHINE_PROMETHEUS` | Porta de métricas do Prometheus | `9090` |
| | `PORT_FRONTEND_TEMPO` | Porta de consulta de traces do Tempo | `3200` |
| | `PORT_SEND_TRACES_TEMPO` | Porta de ingestão OTLP (gRPC/HTTP) | `4318` |
| | `HOME_PATH` | Caminho do projeto no host para mapeamento | `.` ou caminho absoluto |
| **Minio Environments** | `PORT_MACHINE_API_MINIO` | Porta da API S3 exposta no host | `9000` |
| | `PORT_MACHINE_WEB_MINIO` | Porta da interface web do MinIO exposta no host | `9001` |
| | `MINIO_USER` | Usuário raiz do MinIO | `admin` |
| | `MINIO_PASSWORD` | Senha raiz do MinIO | `password` |
| | `MINIO_REDIRECT` | URL de redirecionamento da console web | `http://localhost:9001` |

### 4.3 Inicialização das Redes Compartilhadas
Execute uma única vez no terminal para criar os barramentos de rede isolados do Docker:
```bash
docker network create observability-net
docker network create management-net
```

### 4.4 Subida dos Serviços Principais
Para inicializar os containers com compilação local:
```bash
docker compose --env-file .env -f docker-compose-development.yml up --build -d
```

Para verificar se todos os serviços subiram com sucesso (`Up`):
```bash
docker compose -f docker-compose-development.yml ps
```

### 4.5 Encerramento dos Serviços
Para parar a execução mantendo o estado do banco e dos arquivos salvos:
```bash
docker compose --env-file .env -f docker-compose-development.yml down
```

---

## 5. População do Ambiente, Dados Iniciais (Seeds) e Fluxo Operacional

### 5.1 Execução Automática de Migrations
Ao iniciar o container do backend, o Entity Framework Core aplica automaticamente todas as migrações estruturais do banco de dados e executa a classe de inicialização de dados (`DbInitializer.cs`), populando tabelas de domínio (campi, cursos, perfis e tipos de documentos) e criando a conta do Administrador inicial.

### 5.2 Credencial de Acesso Inicial (Seed)
O banco de dados inicializa com **apenas um usuário pré-configurado** (o administrador do sistema):

| Perfil de Acesso | E-mail Institucional | Senha Padrão | Escopo de Acesso |
| :--- | :--- | :--- | :--- |
| **Administrador / Suporte** | `dev-test@ifpe.edu.br` | `Senha@123` | Acesso total ao painel administrativo e cadastro manual de usuários. |

> **Nota técnica:** Todas as senhas trafegam por hashing seguro via BCrypt na camada de persistência.

---

### 5.3 Ordem Obrigatória de Configuração de Usuários e Regras de Negócio

> [!IMPORTANT]
> **REGRAS OBRIGATÓRIAS DO SISTEMA:**
> 1. **Cadastrar o Docente ANTES do Discente:** Para que o discente consiga submeter a proposta de TCC, é obrigatório selecionar um professor orientador ativo. Se o discente for criado primeiro, a lista de orientadores virá vazia e o fluxo será travado.
> 2. **Isolamento por Campus e Curso (`CampiCourse`):** O sistema filtra os orientadores disponíveis estritamente pelo par **Campus e Curso** do discente. Portanto, **o docente e o discente DEVEM ser cadastrados no mesmo Campus e no mesmo Curso**. Se pertencerem a cursos ou campi distintos, o professor não aparecerá para o aluno.
> 3. **Domínio de E-mail Institucional:** O validador do sistema exige ponto antes de `ifpe.edu.br` (ex: `orientador@docente.ifpe.edu.br` ou `orientador@belojardim.ifpe.edu.br`).

#### 1️⃣ Cadastro da Conta do Docente (Orientador)
1. Acesse o sistema no navegador: [http://localhost:3000](http://localhost:3000).
2. Efetue login com a conta de Administrador:
   * **E-mail:** `dev-test@ifpe.edu.br`
   * **Senha:** `Senha@123`
3. No menu lateral, acesse **Novo Usuário** (`/newUser`).
4. Preencha os dados do docente:
   * **Nome Completo:** Ex. *Professor Orientador*
   * **Perfil:** Selecione `Orientador` (`ADVISOR`)
   * **E-mail Institucional:** Use um e-mail com subdomínio (ex: `orientador@docente.ifpe.edu.br`)
   * **CPF e SIAPE:** Preencha com valores válidos (SIAPE mínimo de 3 dígitos)
   * **Titulação:** Preencha a titulação acadêmica (ex: *Mestre* ou *Doutor*)
   * **Campus:** Selecione um campus (Exemplo: `IFPE - Belo Jardim`)
   * **Curso:** Selecione um curso (Exemplo: `Engenharia de Software`) *(guarde essa combinação para o aluno)*
5. Clique em **Cadastrar**.
6. Efetue **Logout** do painel administrativo.

#### 2️⃣ Definição de Senha do Docente
1. Na tela de login ([http://localhost:3000](http://localhost:3000)), clique no link **"Esqueceu a senha?"** (`/forgotPassword`).
2. Digite o e-mail do docente cadastrado e confirme.
3. Abra a caixa de entrada do Mailpit no navegador: [http://localhost:8025](http://localhost:8025).
4. Abra o e-mail de recuperação recebido e copie o **código de verificação**.
5. Volte para a aplicação, preencha o código, defina a senha de acesso (ex: `Senha@123`) e conclua a ativação.

#### 3️⃣ Primeiro Acesso e Autocadastro do Discente
1. Na tela de login ([http://localhost:3000](http://localhost:3000)), clique no botão **"Primeiro acesso (Criar conta de estudante)"** (`/firstAccess`).
2. Informe um e-mail institucional acadêmico (ex: `aluno@discente.ifpe.edu.br`).
3. Acesse o Mailpit em [http://localhost:8025](http://localhost:8025) e copie o código OTP de 6 caracteres.
4. Insira o código na aplicação para ser direcionado ao formulário de cadastro (`/autoRegister`).
5. Preencha os dados do estudante:
   * **Nome, Matrícula, CPF, Telefone, Turma e Turno.**
   * ⚠️ **Campus e Curso:** Selecione **obrigatoriamente o mesmo Campus e Curso** em que cadastrou o docente no Passo 1 (Exemplo: `IFPE - Belo Jardim` e `Engenharia de Software`).
   * **Senha:** Defina a senha do aluno.
6. Clique em **Concluir cadastro e acessar**. O sistema fará o login automático e redirecionará para a tela de abertura de proposta (`/newTCC`).

#### 4️⃣ Submissão da Proposta de TCC (Discente)
1. Na tela aberta (`/newTCC`), vá até o campo **"Selecione o Professor Orientador"**.
2. O docente cadastrado no Passo 1 aparecerá disponível na lista. Selecione-o.
3. Preencha o **Título** e o **Resumo** da proposta.
4. Conclua a submissão e efetue logout.

#### 5️⃣ Avaliação e Aprovação da Proposta (Docente)
1. Acesse [http://localhost:3000](http://localhost:3000) e faça login como Docente.
2. Acesse a listagem de propostas / TCCs em andamento (`/ongoingTCCs`).
3. Localize a proposta enviada pelo aluno, analise os dados e clique em **Aprovar**. O TCC passará para o estado ativo no sistema.

---

### 5.4 Repositório de Armazenamento de Documentos (MinIO)
O MinIO atua como storage de objetos para os arquivos finais de TCC submetidos e documentos assinados. Os templates dos documentos (termos, anexos e fichas) já são nativamente processados via HTML/Scriban no próprio backend, não sendo necessário nenhum upload manual de templates:

1. Acesse a console web do MinIO em [http://localhost:9001](http://localhost:9001) com usuário `admin` e senha `password`.
2. Certifique-se de que o bucket configurado na variável `MINIO_BUCKET_NAME` exista (padrão: **`document-tccs-example`**). Caso não exista, clique em **Create Bucket** e crie-o com esse identificador exato.

---

## 6. Verificação de Integridade e Smoke Tests

### 6.1 Mapeamento das Portas e Interfaces Web

| Serviço | URL de Acesso | Descrição |
| :--- | :--- | :--- |
| **Aplicação Web (Frontend)** | [http://localhost:3000](http://localhost:3000) | Interface gráfica do usuário. |
| **API REST / Swagger UI** | [http://localhost:8080/swagger](http://localhost:8080/swagger) | Documentação OpenAPI interativa. |
| **Servidor SMTP (Mailpit)** | [http://localhost:8025](http://localhost:8025) | Caixa de entrada de e-mails em desenvolvimento. |
| **Storage S3 (MinIO Console)** | [http://localhost:9001](http://localhost:9001) | Gestor de buckets e documentos gerados. |
| **Painel de Métricas (Grafana)** | [http://localhost:3001](http://localhost:3001) | Dashboards de performance e logs. |

### 6.2 Comandos de Validação Rápida via Terminal

**Checagem do estado dos containers:**
```bash
docker compose -f docker-compose-development.yml ps
```
*Critério de aceite:* todos os serviços devem constar com status `Up` ou `Up (healthy)`.

**Teste de conectividade HTTP (Frontend, Backend e Mailpit):**
```bash
curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:8080/swagger/index.html
curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:3000
curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:8025
```
*Critério de aceite:* retorno do código de status `200` para todos os endpoints.

**Teste de autenticação na API (Administrador):**
```bash
curl.exe -s -X POST http://localhost:8080/api/Auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"dev-test@ifpe.edu.br\",\"password\":\"Senha@123\"}"
```
*Critério de aceite:* payload JSON contendo `accessToken` válido.

**Execução da suíte de testes automatizados do Backend:**
```bash
dotnet test backend/gestaotcc.Test/gestaotcc.Test.csproj
```
*Critério de aceite:* 141 testes unitários aprovados (0 falhas).

---

## 7. Monitoramento e Inspeção de Logs

### 7.1 Visualização via Docker CLI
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

### 7.2 Visualização Centralizada via Loki
Com a stack de observabilidade ativa (`docker-compose-observability.yml`), acesse o Grafana em [http://localhost:3001](http://localhost:3001), selecione a fonte de dados Loki e consulte registros com filtros como `{container_name="gestao-backend"}`.

---

## 8. Reinicialização e Recompilação de Serviços

### 8.1 Reinicialização sem Interrupção do Banco
```bash
docker compose -f docker-compose-development.yml restart backend
docker compose -f docker-compose-development.yml restart frontend
```

### 8.2 Recompilação a Quente de um Módulo Específico
Caso ocorra alteração de código que demande novo build sem afetar os dados em execução:
```bash
docker compose -f docker-compose-development.yml up -d --no-deps --build backend
```

---

## 9. Pipeline de CI/CD e Procedimento de Deploy

### 9.1 Esteira Automatizada (GitHub Actions)
O fluxo de publicação e deploy contínuo opera sob a branch `main` por meio dos workflows `.github/workflows/production-back.yml` e `.github/workflows/production-front.yml`:
* **Versionamento Semântico:** Avaliação automática do template de PR (`novo-marco`, `nova-feature-refactor`, `bug-fix`) com emissão de tag SemVer (`vX.Y.Z`).
* **Auditoria de Vulnerabilidades (Trivy):** Varredura de segurança na imagem gerada, interrompendo a esteira caso existam vulnerabilidades classificadas como `CRITICAL`.
* **Publicação no GitHub Container Registry (GHCR):** Envio das imagens identificadas para o repositório oficial da organização.
* **Acionamento do Webhook do Portainer:** Disparo HTTP automatizado para a VM de produção atualizando os containers em execução sem downtime.
* **Geração da Release:** Criação da release no GitHub consolidando o changelog dos itens fechados.

### 9.2 Deploy Manual em Servidor de Produção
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

## 10. Procedimento de Rollback

### 10.1 Rollback de Versão de Imagem
Caso uma atualização introduza regressão crítica em produção:
1. No arquivo `docker-compose-prod.yml`, substitua a tag `:latest` pela tag da versão anterior estável conhecida (exemplo: `ghcr.io/ifpebj-ti/gestaotccs-backend:v2.9.3`).
2. Aplique a reimplantação imediata:
   ```bash
   docker compose --env-file .env -f docker-compose-prod.yml up -d
   ```
   *(O procedimento correspondente pode ser executado via interface gráfica do Portainer na seção de edição da Stack).*

### 10.2 Rollback Estrutural de Banco de Dados
Caso seja necessário reverter uma alteração de esquema no PostgreSQL:
```bash
dotnet ef database update <NomeDaMigrationAnterior> \
  --project backend/gestaotcc.Infra \
  --startup-project backend/gestaotcc.WebApi
```

---

## 11. Resolução de Problemas Comuns (Troubleshooting)

### 11.1 Falha: `network observability-net not found`
* **Causa:** Inicialização do compose sem a criação prévia das redes de barramento externo.
* **Resolução:** Executar `docker network create observability-net` e `docker network create management-net`.

### 11.2 Conflito de Porta em Execução (`bind: address already in use`)
* **Causa:** Presença de processos locais ocupando portas padrão (ex: PostgreSQL local na porta 5432).
* **Resolução:** Alterar o mapeamento de porta externa no arquivo `.env` (ex: `PORT_MACHINE_POSTGRES=5433`) ou finalizar o processo hospedeiro em conflito.

### 11.3 Lista de Orientadores Vazia na Submissão de TCC
* **Causa:** O orientador não foi cadastrado previamente ou foi vinculado a um **Campus/Curso diferente** do estudante logado.
* **Resolução:** Certifique-se de que o docente foi cadastrado pelo administrador com perfil `ADVISOR` e exatamente com o mesmo Campus e Curso selecionados no autocadastro do discente.

### 11.4 Falha no Cadastro de Usuário: "Usuário com e-mail já existe"
* **Causa:** O banco de dados preservou registros de execuções anteriores no volume Docker.
* **Resolução:** Para zerar o banco e aplicar seeds limpas, execute:
  ```bash
  docker compose -f docker-compose-development.yml down -v
  docker compose --env-file .env -f docker-compose-development.yml up -d
  ```

### 11.5 Código de E-mail de Primeiro Acesso Não Recebido
* **Causa:** Variável de ambiente `MAILSETTINGS_HOST` configurada incorretamente no `.env`.
* **Resolução:** Garantir que `MAILSETTINGS_HOST=mailpit` e `MAILSETTINGS_PORT=1025` no arquivo `.env`. As mensagens são interceptadas e visualizadas em [http://localhost:8025](http://localhost:8025).