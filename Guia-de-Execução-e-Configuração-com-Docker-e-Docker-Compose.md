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
├── docker-compose.yml
└── docker-compose-development.yml
```
## 🌐 Dockerfile Frontend

Configuração do dockerfile para imagem do frontend

```dockerfile
# Etapa 1: Build da aplicação
FROM node:18-alpine AS builder

# Define diretório de trabalho
WORKDIR /app

# Copia os arquivos de dependência primeiro para aproveitar o cache
COPY package*.json ./

# Instala as dependências
RUN npm install

# Copia o restante da aplicação
COPY . ./

ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL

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

Antes de configurar o docker compose, você precisa das seguintes variáveis de ambiente:

## ✅ Variáveis de Ambiente Necessárias

Antes de rodar o Docker Compose, defina as seguintes variáveis de ambiente:

| Variável                   | Descrição                                                                 |
|---------------------------|---------------------------------------------------------------------------|
| `ASPNETCORE_ENVIRONMENT`  | Define o ambiente de execução do backend (`Development` ou `Production`)  |
| `POSTGRES_USER`           | Nome de usuário do banco de dados PostgreSQL                              |
| `POSTGRES_PASSWORD`       | Senha do usuário do banco de dados                                        |
| `POSTGRES_DB`             | Nome do banco de dados PostgreSQL                                         |
| `NEXT_PUBLIC_API_URL`     | URL da API usada pelo frontend (ex: `http://localhost:8080/api`)          |
| `PORT_MACHINE_BACKEND`    | Porta exposta na máquina para o backend (ex: `8080`)                      |
| `PORT_CONTAINER_BACKEND`  | Porta interna do container do backend (ex: `8080`)                        |
| `PORT_MACHINE_FRONTEND`   | Porta exposta na máquina para o frontend (ex: `3000`)                     |
| `PORT_CONTAINER_FRONTEND` | Porta interna do container do frontend (ex: `3000`)                       |
| `PORT_MACHINE_POSTGRES`   | Porta exposta na máquina para o PostgreSQL (ex: `5432`)                   |
| `PORT_CONTAINER_POSTGRES` | Porta interna do container do PostgreSQL (ex: `5432`)                     |

## ⚙️ Configuração do Docker Compose Para Ambiente de Testes

No arquivo `docker-compose-development.yml`, os quatros serviços principais são definidos:

```yaml
version: '3.8'

services:
  backend:
    build:
      context: ./backend
    container_name: gestao-backend
    ports:
      - "${PORT_MACHINE_BACKEND}:${PORT_CONTAINER_BACKEND}"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development

  frontend:
    build:
      context: ./frontend
      args:
        NEXT_PUBLIC_API_URL: ${NEXT_PUBLIC_API_URL}
    container_name: gestao-frontend
    ports:
      - "${PORT_MACHINE_FRONTEND}:${PORT_CONTAINER_FRONTEND}"
    depends_on:
      - backend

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
      - "${PORT_MACHINE_POSTGRES}:${PORT_CONTAINER_POSTGRES}"
volumes:
  postgres_data:
```

## ⚙️ Configuração do Docker Compose Para Ambiente de Produção

No arquivo `docker-compose-production.yml`, os quatros serviços principais são definidos:

```yaml
version: '3.8'

services:
  backend:
    image: ghcr.io/seu-usuario/seu-repositorio-backend:tag-a-definir # TODO: substitua com a imagem correta
    container_name: gestao-backend
    ports:
      - "${PORT_MACHINE_BACKEND}:${PORT_CONTAINER_BACKEND}"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production

  frontend:
    image: ghcr.io/seu-usuario/seu-repositorio-frontend:tag-a-definir # TODO: substitua com a imagem correta
    container_name: gestao-frontend
    ports:
      - "${PORT_MACHINE_FRONTEND}:${PORT_CONTAINER_FRONTEND}"
    depends_on:
      - backend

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
      - "${PORT_MACHINE_POSTGRES}:${PORT_CONTAINER_POSTGRES}"

volumes:
  postgres_data:
```

## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, para executar o projeto com docker:

```bash
POSTGRES_USER=test \
POSTGRES_PASSWORD=test \
POSTGRES_DB=test \
NEXT_PUBLIC_API_URL=http://localhost:8080/api \
PORT_MACHINE_BACKEND=8080 \
PORT_CONTAINER_BACKEND=8080 \
PORT_MACHINE_FRONTEND=3000 \
PORT_CONTAINER_FRONTEND=3000 \
PORT_MACHINE_POSTGRES=5432 \
PORT_CONTAINER_POSTGRES=5432 \
docker compose -f docker-compose-development.yml up --build
```
Para parar o projeto com docker:

```bash
POSTGRES_USER=test \
POSTGRES_PASSWORD=test \
POSTGRES_DB=test \
NEXT_PUBLIC_API_URL=http://localhost:8080/api \
PORT_MACHINE_BACKEND=8080 \
PORT_CONTAINER_BACKEND=8080 \
PORT_MACHINE_FRONTEND=3000 \
PORT_CONTAINER_FRONTEND=3000 \
PORT_MACHINE_POSTGRES=5432 \
PORT_CONTAINER_POSTGRES=5432 \
docker compose -f docker-compose-development.yml down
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

## ☑ Conclusão
Após a conclusão, os serviços estarão disponíveis em:

- 🌐 Frontend: `http://localhost:3000`
- 🧠 API: `http://localhost:8080/api/(endpoints)`
- 📄 Swagger/OpenAPI (se estiver em ambiente de desenvolvimento): `http://localhost:8080/swagger/index.html`