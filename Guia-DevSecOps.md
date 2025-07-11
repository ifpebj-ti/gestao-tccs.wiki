## 1. Introdução

Este documento detalha a implementação das práticas de DevSecOps no projeto de Gradus Flow. Abordaremos o pipeline de Integração Contínua/Entrega Contínua (CI/CD), a automação do deploy, as estratégias de monitoramento e as medidas de segurança, com o objetivo primordial de assegurar a entrega contínua de software seguro e de alta qualidade.

## 2. Pipeline de CI/CD: Integração e Entrega Contínua

O pipeline de CI/CD é um pilar fundamental no ciclo de desenvolvimento de software, capacitando as equipes a desenvolver, testar e implementar novas funcionalidades de maneira ágil e eficiente. A adoção dessa abordagem garante que todas as entregas atendam a critérios rigorosos de aceitação, elevando a qualidade do produto final e fortalecendo a confiança nas versões liberadas. Essa prática acelera a identificação e correção de problemas, promovendo um desenvolvimento mais dinâmico e colaborativo.

<img width="1100" height="1100" alt="guia devsecops" src="https://github.com/user-attachments/assets/09b7dcf3-965c-46a9-a5c9-e3453dc37ea4" />

### 2.1. Planejamento

O ciclo de desenvolvimento inicia-se com o Product Owner (PO) definindo as User Stories. Essas histórias, que descrevem as funcionalidades e requisitos do sistema, são registradas como *issues* no GitHub, proporcionando uma visão clara para a equipe de desenvolvimento. A ferramenta de *issues* do GitHub é utilizada para gerenciar o backlog de tarefas e acompanhar o progresso.

### 2.2. Desenvolvimento

Nesta fase, a equipe de desenvolvimento realiza *commits* de código em *branches* específicas, vinculadas às *issues* criadas. O fluxo de trabalho adota o GitHub Flow:

- Cada nova funcionalidade ou correção de *bug* é desenvolvida em uma *branch* isolada.
- Após o desenvolvimento, a equipe abre um *Pull Request* (PR) para revisão por outros desenvolvedores, garantindo a qualidade do código.
- Com a aprovação, o código é mesclado à *branch* principal (`Main`). Este processo colaborativo assegura que o código seja revisado antes de ser integrado à base de código principal.

### 2.3. Testes e Geração de Artefatos (Build Pack)

As GitHub Actions são acionadas automaticamente a cada novo *commit* ou criação de *Pull Request* no processo de integração contínua. Elas são responsáveis por automatizar as seguintes tarefas:

- **Lint:** Validação do estilo de código utilizando ferramentas como o ESLint, garantindo a conformidade com os padrões definidos.
- **SAST (Static Application Security Testing):** A análise de segurança estática do código é realizada pelo SonarQube, que identifica vulnerabilidades sem a necessidade de executar o sistema.

Após as verificações de estilo e segurança, a imagem da aplicação é construída e preparada para uso. A imagem gerada, então, passa por uma série de testes automatizados para garantir a qualidade do sistema:

- **Testes Unitários:** Verificam o funcionamento correto de unidades individuais de código (funções, classes, etc.).
- **Análise de Imagem:** A imagem aprovada é analisada com o Docker Scout, que realiza uma verificação para garantir que ela está segura e não contém vulnerabilidades conhecidas.

Finalmente, a imagem aprovada é enviada para o GitHub Packages, que funciona como um Container Registry, armazenando as versões prontas da aplicação para o deploy.

## 3. Deploy, Monitoramento e Proxy Reverso

O deploy da aplicação é realizado na Azure, que provê a infraestrutura necessária para a execução em produção. Após o deploy, o Portainer é associado via *webhook* na pipeline para buscar as novas versões das imagens armazenadas no GitHub Packages. Uma vez que as novas versões são buscadas, o Portainer atualiza a imagem atualmente em execução da aplicação.

Com as novas versões em vigor, todo acesso à nossa aplicação é roteado através de um proxy reverso, que delega a requisição para o serviço correto. Simultaneamente, o sistema entra em fase de monitoramento contínuo com Grafana e Prometheus, uma combinação eficaz para visualização e coleta de métricas. O Prometheus é encarregado de coletar dados de performance e uso de recursos da aplicação, como tempo de resposta de APIs, uso de CPU e memória, e taxa de requisições. Esses dados são então enviados ao Grafana, que permite a criação de *dashboards* personalizados e a configuração de alertas para monitoramento em tempo real. Essa abordagem proativa auxilia no rastreamento do desempenho, identificação de falhas e manutenção contínua da segurança da aplicação em produção.

## 4. Conclusão

Este fluxo de trabalho incorpora práticas modernas de DevSecOps, integrando a segurança desde as etapas iniciais do ciclo de desenvolvimento. A automação de testes e análises de segurança garante que a aplicação seja continuamente testada, segura e pronta para deploy com mínima intervenção manual, resultando em entregas mais rápidas e confiáveis.