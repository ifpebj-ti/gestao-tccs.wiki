# Arquitetura do GradusFlow

| Item | Descrição |
| --- | --- |
| Sistema | GradusFlow — Sistema de Gestão de TCCs |
| Revisão do documento | 10/12/2026 |
| Escopo | Arquitetura da aplicação, seus serviços de apoio e formas de execução |

## 1. Visão geral

O GradusFlow é uma aplicação web para apoiar o gerenciamento de Trabalhos de Conclusão de Curso. A solução reúne uma interface web, uma API e serviços de persistência e integração.

A interface é acessada pelo navegador e consome a API HTTP do sistema. A API coordena os casos de uso, aplica autenticação e autorização e acessa os serviços de dados, armazenamento de arquivos, e-mail e tarefas em segundo plano.

A aplicação é organizada em camadas para separar a apresentação, os casos de uso, o domínio e as integrações técnicas. Os serviços são executados em contêineres e configurados de acordo com o ambiente.

## 2. Diagrama de contexto

O diagrama apresenta o sistema como uma unidade e mostra seus principais usuários e serviços externos ou de apoio.

```mermaid
flowchart LR
    pessoas["Pessoas usuárias<br/>Estudantes, orientadores,<br/>bancas e equipes acadêmicas"]
    sistema["GradusFlow<br/>Gestão de TCCs"]

    pessoas -->|"Acesso pelo navegador<br/>HTTPS"| sistema

    google["Google OpenID Connect<br/>(opcional)"]
    smtp["Servidor SMTP"]
    postgres[("PostgreSQL")]
    objetos["Armazenamento de objetos<br/>API compatível com S3"]
    observabilidade["Serviços de observabilidade<br/>(quando configurados)"]

    sistema -->|"Autenticação federada"| google
    sistema -->|"Envio de mensagens"| smtp
    sistema -->|"Dados relacionais"| postgres
    sistema -->|"Documentos e arquivos"| objetos
    sistema -->|"Métricas, logs e traces"| observabilidade
```

O Google OpenID Connect é habilitado quando as credenciais e URLs necessárias estão configuradas. No ambiente de desenvolvimento, o armazenamento compatível com S3 é fornecido pelo Garage, e o serviço de e-mail pode ser substituído pelo Mailpit. Em outros ambientes, os endpoints são definidos pela configuração correspondente.

## 3. Diagrama de contêineres

O diagrama detalha os principais processos e serviços que compõem a aplicação e suas comunicações.

```mermaid
flowchart LR
    browser["Navegador"]
    proxy["Proxy reverso do ambiente<br/>por exemplo, Nginx Proxy Manager"]

    subgraph app["GradusFlow"]
        frontend["Frontend<br/>Next.js, React e TypeScript"]
        api["API<br/>ASP.NET Core e .NET 10<br/>Controllers, casos de uso e Hangfire"]
        migrations["Processo de migração<br/>imagem do backend"]
        database[("PostgreSQL 15")]
    end

    storage["Armazenamento S3 compatível<br/>Garage no desenvolvimento"]
    smtp["Servidor SMTP<br/>Mailpit no desenvolvimento"]
    google["Google OpenID Connect<br/>(opcional)"]

    subgraph obs["Observabilidade — stack separada"]
        prometheus["Prometheus"]
        loki["Loki"]
        tempo["Tempo"]
        grafana["Grafana"]
    end

    browser -->|"HTTPS"| proxy
    proxy --> frontend
    proxy --> api
    frontend -->|"HTTP API<br/>URL configurada no ambiente"| api

    migrations -->|"Aplica migrations e inicialização"| database
    api --> database
    api --> storage
    api --> smtp
    api --> google

    api -->|"Métricas"| prometheus
    api -->|"Logs, quando configurado"| loki
    api -->|"Traces via OTLP"| tempo

    prometheus --> grafana
    loki --> grafana
    tempo --> grafana
```

O proxy reverso e a stack de observabilidade podem ser executados separadamente dos contêineres principais. A presença desses componentes no diagrama representa a arquitetura de integração; a configuração e o estado operacional dependem do ambiente.

## 4. Organização em camadas

O back-end é dividido em projetos com responsabilidades distintas:

| Projeto | Responsabilidade |
| --- | --- |
| `gestaotcc.WebApi` | Endpoints HTTP, autenticação, autorização, validação, middlewares e configuração da aplicação |
| `gestaotcc.Application` | Casos de uso e contratos para acesso a serviços e recursos externos |
| `gestaotcc.Domain` | Entidades, DTOs, resultados e conceitos centrais do domínio |
| `gestaotcc.Infra` | Persistência e implementações dos gateways de banco de dados, arquivos, e-mail e outros serviços |
| `gestaotcc.Test` | Testes automatizados do back-end |

A camada WebApi recebe as solicitações e encaminha o processamento aos casos de uso da camada Application. A Application utiliza os conceitos e tipos do Domain e depende de contratos para acessar recursos externos. A Infra implementa esses contratos e é conectada à aplicação durante a inicialização.

Essa organização mantém as regras de negócio separadas dos detalhes de HTTP, banco de dados e provedores externos.

## 5. Front-end

O front-end é uma aplicação web construída com Next.js, React e TypeScript. Ele apresenta as funcionalidades de acordo com os perfis e fluxos do sistema, como cadastro, acompanhamento de TCCs, documentos, orientações e avaliações.

As solicitações de dados e operações são enviadas à API usando a URL definida para cada ambiente. Formulários e validações utilizam React Hook Form e Zod. A interface controla a apresentação das ações; a API continua responsável por validar autenticação, permissões e acesso aos recursos.

## 6. API e fluxo de requisições

A API é implementada em ASP.NET Core e .NET 10. Seus controllers recebem as solicitações HTTP, aplicam validações e invocam os casos de uso correspondentes.

Em linhas gerais, uma solicitação percorre estas etapas:

1. O navegador acessa o front-end pelo endereço configurado.
2. O front-end envia uma solicitação à API.
3. A API verifica a sessão ou o token e aplica as políticas de autorização.
4. O controller encaminha a operação para um caso de uso.
5. O caso de uso aplica as regras do fluxo e acessa os gateways necessários.
6. A Infra consulta ou atualiza o PostgreSQL, o armazenamento de objetos ou outros serviços.
7. A API devolve uma resposta HTTP ao front-end.

Erros e entradas inválidas são tratados pela API para produzir respostas padronizadas. A documentação OpenAPI/Swagger é disponibilizada conforme as configurações do ambiente.

## 7. Autenticação e autorização

A aplicação oferece autenticação por credenciais do sistema e integração opcional com Google OpenID Connect.

Para solicitações do navegador, o sistema utiliza uma sessão associada a um cookie `HttpOnly`. O estado da sessão é mantido no PostgreSQL, e o token de sessão não fica disponível diretamente ao JavaScript da página.

A API também aceita autenticação baseada em bearer token para os fluxos que utilizam esse mecanismo. A política de autorização exige autenticação por padrão; endpoints que podem ser acessados anonimamente são identificados explicitamente.

Além de verificar o perfil, as operações podem validar o vínculo do usuário com o TCC e com o recurso solicitado. Ocultar uma ação na interface não substitui essa verificação feita no back-end.

## 8. Persistência e documentos

### 8.1 PostgreSQL

O PostgreSQL armazena os dados relacionais utilizados pela aplicação. O acesso é implementado com Entity Framework Core e Npgsql.

As migrations atualizam o esquema do banco. No Compose de produção, um processo de migração executa essa etapa antes da inicialização da API. O banco também é utilizado pelo Hangfire e pelo serviço de sessão do navegador.

### 8.2 Armazenamento de objetos

Os arquivos são armazenados por meio de uma API compatível com Amazon S3. O back-end utiliza o AWS SDK for .NET; endpoint, credenciais e bucket são fornecidos pela configuração do ambiente.

O Compose de desenvolvimento inclui o Garage como implementação local desse serviço. O Compose de produção recebe o endpoint de armazenamento externamente, permitindo que o serviço utilizado seja definido pelo ambiente.

O PostgreSQL mantém os dados relacionais da aplicação. O armazenamento de objetos mantém os arquivos e documentos tratados pelos fluxos do sistema.

## 9. E-mail e tarefas em segundo plano

### 9.1 E-mail

O envio de mensagens utiliza SMTP, configurado por ambiente. No Compose de desenvolvimento, o Mailpit pode ser usado para receber mensagens de teste localmente. Em outros ambientes, a aplicação utiliza o servidor SMTP configurado.

### 9.2 Hangfire

O Hangfire executa tarefas recorrentes em segundo plano e utiliza o PostgreSQL para persistir o estado dos trabalhos.

Entre as rotinas configuradas estão o reenvio de convites, o processamento de assinaturas pendentes e a remoção de PDFs preenchidos, conforme as regras do sistema. O painel do Hangfire não é exposto pela aplicação.

## 10. Observabilidade

A API pode exportar diferentes sinais de telemetria:

| Sinal | Instrumentação e destino |
| --- | --- |
| Métricas | OpenTelemetry e endpoint coletado pelo Prometheus |
| Traces | OpenTelemetry exportado por OTLP para o Tempo configurado |
| Logs | Serilog e destino Loki quando configurado |

O Grafana pode consultar Prometheus, Loki e Tempo para visualização. A stack correspondente possui configuração própria e pode ser executada separadamente da aplicação.

A arquitetura prevê esses caminhos de telemetria, mas a existência da configuração no repositório não comprova que a coleta, os painéis ou os serviços estejam ativos em todos os ambientes.

## 11. Execução local e produção

### 11.1 Desenvolvimento

O arquivo `docker-compose-development.yml` descreve um ambiente local com:

- front-end;
- API;
- PostgreSQL;
- Garage para armazenamento de objetos;
- Mailpit para testes de e-mail.

As portas dos serviços são publicadas no loopback do host. As configurações de banco de dados, autenticação, armazenamento, Google e e-mail são fornecidas pelo ambiente local.

### 11.2 Produção

O arquivo `docker-compose-prod.yml` descreve os principais serviços da aplicação:

- front-end;
- API;
- PostgreSQL;
- processo de migração e inicialização do banco.

A API só é iniciada depois que o banco está saudável e o processo de migração termina. As imagens do front-end e do back-end são obtidas do GitHub Container Registry.

O armazenamento S3, o SMTP, o proxy reverso e as stacks de observabilidade e gerenciamento são configurados de acordo com o ambiente. O Compose principal da aplicação não define todos esses serviços como parte da mesma stack.

### 11.3 Redes

Os arquivos Compose separam os serviços por redes, como `front_net` e `back_net`. O front-end comunica-se com a API; o PostgreSQL participa da rede de back-end. Redes de observabilidade e gerenciamento podem ser externas e compartilhadas com stacks próprias.

Nas configurações Compose documentadas, as portas publicadas dos serviços são vinculadas ao loopback do host. O acesso externo deve passar pelo proxy reverso configurado no ambiente.

## 12. Tecnologias principais

| Área | Tecnologias e serviços |
| --- | --- |
| Front-end | Next.js, React e TypeScript |
| Back-end | ASP.NET Core e .NET 10 |
| Persistência relacional | PostgreSQL, Entity Framework Core e Npgsql |
| Armazenamento de objetos | API compatível com Amazon S3; Garage no desenvolvimento |
| Integração S3 | AWS SDK for .NET |
| Tarefas em segundo plano | Hangfire com PostgreSQL |
| Autenticação federada | Google OpenID Connect, quando habilitado |
| E-mail | SMTP; Mailpit no desenvolvimento |
| Observabilidade | OpenTelemetry, Prometheus, Loki, Tempo e Grafana |
| Contêineres | Docker e Docker Compose |
| API | HTTP e Swagger/OpenAPI |

## 13. Configuração e segurança

A configuração é fornecida por variáveis de ambiente e pelos arquivos específicos de cada serviço. Isso permite utilizar endpoints e credenciais diferentes em desenvolvimento e produção.

Segredos e credenciais reais devem ser armazenados em mecanismos próprios do ambiente e nunca devem ser incluídos nesta documentação ou versionados no repositório.

O back-end é responsável por validar autenticação, autorização, entradas e acesso a recursos. Os serviços de banco, armazenamento, e-mail e observabilidade devem ser configurados com as permissões e a exposição necessárias para cada ambiente.

## 14. Limites da arquitetura descrita

Este documento descreve a arquitetura representada pelos projetos e arquivos de configuração do repositório. A configuração em execução pode variar entre desenvolvimento, testes e produção.

O diagrama não comprova, por si só, a disponibilidade de serviços, a configuração de certificados e DNS, a realização de backups, a operação de dashboards ou a versão implantada. Essas informações devem ser verificadas na documentação operacional e nas evidências do ambiente correspondente.