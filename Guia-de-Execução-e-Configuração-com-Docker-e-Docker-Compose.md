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
└── frontend/config/nginx.conf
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

# Permite passar qual env usar no build
ARG ENV_FILE

# Copia o env correto para .env (Next lê automaticamente)
RUN cp $ENV_FILE .env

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

- ASPNETCORE_ENVIRONMENT=
  - (Altera o ambiente do backend: Development, Production)
- NODE_ENV=
  - (Altera o ambiente do frontend: development, production)
- POSTGRES_USER=
  - (Nome de usuário para acessar o banco)
- POSTGRES_PASSWORD=
  - (Senha de usuário para acessar o banco)
- POSTGRES_DB=
  - (Nome do banco de dados)
- NEXT_PUBLIC_API_URL=
  - (Dentro dos arquivos .env no frontend. Declara a URL do backend para requisições)

## ⚙️ Configuração do Docker Compose Para Ambiente de Testes

No arquivo `docker-compose-development.yml`, os quatros serviços principais são definidos:

```yaml
version: '3.8'

services:
  backend:
    build:
      context: ./backend
    container_name: gestao-backend
    expose:
      - "8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development

  frontend:
    build:
      context: ./frontend
      args:
        ENV_FILE: .env.development
    container_name: gestao-frontend
    expose:
      - "3000"
    environment:
      - NODE_ENV=development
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
      - "5432:5432"

  nginx:
    image: nginx:alpine
    container_name: gestao-nginx
    ports:
      - "4200:80"
    depends_on:
      - frontend
      - backend
    volumes:
      - ./frontend/config/nginx.conf:/etc/nginx/conf.d/default.conf:ro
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
      - "8080:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production

  frontend:
    image: ghcr.io/seu-usuario/seu-repositorio-frontend:tag-a-definir # TODO: substitua com a imagem correta
    container_name: gestao-frontend
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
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
      - "5432:5432"

volumes:
  postgres_data:

```

## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, para executar o projeto com docker:

```bash
POSTGRES_USER=test POSTGRES_PASSWORD=test POSTGRES_DB=test docker compose -f docker-compose-development.yml up -d --build
```

Após a conclusão, os serviços estarão disponíveis em:

- 🌐 Frontend: `http://localhost:4200`
- 🧠 API: `http://localhost:4200/api/(endpoints)`
- 📄 Swagger/OpenAPI (se estiver em ambiente de desenvolvimento): `http://localhost:4200/openapi/v1.json`