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
│   └── (projeto Next.js)
│
├── docker-compose.yml
└── frontend/config/nginx.conf
```

## 🔑 Variáveis de Ambiente

Antes de configurar o docker compose, você precisa das seguintes variáveis de ambiente:

- ASPNETCORE_ENVIRONMENT=
  - (Altera o ambiente do backend)
- NODE_ENV=
  - (Altera o ambiente do frontend)

## ⚙️ Configuração do Docker Compose

No arquivo `docker-compose.yml`, os três serviços principais são definidos:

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
    container_name: gestao-frontend
    expose:
      - "3000"
    environment:
      - NODE_ENV=development
    depends_on:
      - backend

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
```

## 🌐 Configuração do Nginx

O proxy reverso redireciona as requisições para os serviços apropriados:

```nginx
server {
  listen 80;

  # Proxy para o frontend
  location / {
    proxy_pass http://frontend:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }

  # Proxy para a API
  location /api/ {
    proxy_pass http://backend:8080;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  # Página de erro padrão
  error_page 404 /404.html;
}
```

> 💡 Você pode criar um `404.html` no seu frontend ou servir um arquivo estático personalizado para erros.


## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, execute o projeto com:

```bash
docker compose up --build
```

Após a conclusão, os serviços estarão disponíveis em:

- 🌐 Frontend: `http://localhost:4200`
- 🧠 API: `http://localhost:4200/api/(endpoints)`
- 📄 Swagger/OpenAPI (se estiver em ambiente de desenvolvimento): `http://localhost:4200/api/openapi/v1.json`