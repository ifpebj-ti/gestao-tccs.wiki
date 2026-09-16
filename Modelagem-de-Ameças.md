Nota de Versão: Atualização 2.0 (Setembro/2026) — Revisão arquitetural, aplicação da matriz quantitativa DREAD, conformidade LGPD/OWASP e análise de código da API .NET 8.

# Documento de Modelagem de Ameaças (Threat Modeling)
## Sistema de Gestão de Trabalhos de Conclusão de Curso (Gestão-TCCs)

---

| Informação | Detalhe |
| :--- | :--- |
| **Projeto** | Sistema de Gestão de TCCs |
| **Instituição** | Instituto Federal de Educação, Ciência e Tecnologia de Pernambuco (IFPE) |
| **Versão do Documento** | 2.0 |
| **Data de Criação** | Setembro de 2026 |
| **Metodologia Aplicada** | STRIDE (Microsoft) + DREAD + OWASP Top 10 (2021) + Diretrizes LGPD |
| **Classificação da Informação** | Interno / Acadêmico |

---

## 1. Introdução e Contexto

### 1.1 Objetivo
Este documento apresenta o mapeamento sistemático de segurança da informação e a **modelagem de ameaças** para o **Sistema de Gestão de TCCs**, cujo propósito é centralizar, automatizar e formalizar todo o ciclo de vida dos Trabalhos de Conclusão de Curso: desde a submissão da proposta, designação de orientadores, acompanhamento de etapas, agendamento de bancas, emissão e assinatura digital de atas e documentos comprobatórios, até o depósito final da versão aprovada.

Por lidar com documentação acadêmica oficial com valor jurídico (diplomação), dados pessoais sensíveis e propriedade intelectual (pesquisas e patentes em desenvolvimento), o sistema requer rigorosas salvaguardas de confidencialidade, integridade, autenticidade, disponibilidade e não-repúdio.

### 1.2 Escopo Tecnológico Analisado
- **Interface Web (Frontend):** Next.js (React), TypeScript, Tailwind CSS.
- **Camada de Aplicação (Backend API):** ASP.NET Core 8 (.NET 8 Web API), C#, Entity Framework Core.
- **Camada de Dados (SGBD):** PostgreSQL 16.
- **Armazenamento de Objetos (Object Storage):** MinIO (S3-Compatible) para armazenamento de relatórios e monografias em PDF.
- **Processamento Assíncrono:** Hangfire (Jobs em background para notificações e fluxos temporizados).
- **Observabilidade e Telemetria:** Prometheus (métricas), Grafana (dashboards), Loki (logs estruturados) e Tempo (tracing distribuído).
- **Provedores Externos / Integrações:** Provedor de Autenticação/Identidade (Gov.br / JWT interno), Gateway SMTP (envio de códigos de acesso e notificações).

---

## 2. Metodologia de Modelagem

Para assegurar uma abordagem abrangente e em conformidade com as melhores práticas de Engenharia de Segurança de Software (AppSec), foram combinadas as seguintes metodologias:

```
+-------------------------------------------------------------------------+
|                              METODOLOGIA                                |
|                                                                         |
|  1. Decomposição Arquitetural & Diagrama de Fluxo de Dados (DFD)       |
|  2. Mapeamento de Fronteiras de Confiança (Trust Boundaries)            |
|  3. Identificação de Ameaças via STRIDE por Componente e Fluxo         |
|  4. Avaliação Quantitativa de Risco via Matriz DREAD                     |
|  5. Mapeamento de Conformidade com OWASP Top 10 e LGPD                  |
|  6. Plano de Ação e Diretrizes Técnicas de Mitigação                    |
+-------------------------------------------------------------------------+
```

1. **STRIDE:**
   - **S**poofing (Falsificação de identidade): fingir ser outro usuário, serviço ou autoridade.
   - **T**ampering (Adulteração de dados): modificação não autorizada de dados em repouso ou em trânsito.
   - **R**epudiation (Repúdio): incapacidade de comprovar a autoria de uma ação ou transação.
   - **I**nformation Disclosure (Vazamento de informações): acesso indevido a dados confidenciais ou PII.
   - **D**enial of Service (Negação de serviço): indisponibilização de recursos ou degradação do sistema.
   - **E**levation of Privilege (Elevação de privilégio): execução de operações além das permissões concedidas.

2. **DREAD (Scoring de Risco):**
   - **D**amage Potential (Potencial de dano): Gravidade do impacto no negócio/instituição (1-10).
   - **R**eproducibility (Reprodutibilidade): Facilidade de replicar o ataque (1-10).
   - **E**xploitability (Explorabilidade): Esforço técnico e ferramental necessário para o ataque (1-10).
   - **A**ffected Users (Usuários afetados): Proporção de usuários ou ativos impactados (1-10).
   - **D**iscoverability (Facilidade de descoberta): Visibilidade da falha por atacantes (1-10).
   - **Fórmula de Risco:** $\text{Score DREAD} = \frac{D + R + E + A + D}{5}$

---

## 3. Inventário de Ativos Críticos (Assets)

| ID Ativo | Ativo | Classificação | Requisitos de Segurança | Impacto de Violação |
| :--- | :--- | :--- | :--- | :--- |
| **AST-01** | **Dados Pessoais (PII - Alunos, Docentes, Bancas)** | Confidencial (LGPD) | Confidencialidade e Integridade | Multas ANPD, danos à reputação institucional, processos judiciais. |
| **AST-02** | **Monografias e Artigos de TCC** | Restrito / Confidencial até defesa | Confidencialidade e Integridade | Violação de propriedade intelectual, vazamento de patentes ou inovações. |
| **AST-03** | **Atas de Defesa e Folhas de Aprovação** | Crítico / Oficial | Autenticidade, Integridade, Não-Repúdio | Nulidade de processos de graduação, fraudes em emissão de diplomas. |
| **AST-04** | **Assinaturas Digitais e Certificados** | Crítico / Segurança | Não-Repúdio e Autenticidade | Assinaturas falsificadas em atas oficiais, perda de validade jurídica. |
| **AST-05** | **Credenciais de Acesso & Chaves Criptográficas** (Tokens JWT, Senhas com hash Bcrypt, Segredos MinIO/PostgreSQL) | Ultra Secreto | Confidencialidade e Integridade | Comprometimento total da infraestrutura, acesso privilegiado indevido. |
| **AST-06** | **Trilhas de Auditoria e Logs (Loki, Tempo, Serilog)** | Interno / Auditoria | Integridade e Disponibilidade | Impossibilidade de perícia forense ou identificação de autores de fraude. |

---

## 4. Decomposição Arquitetural e Diagramas de Fluxo de Dados (DFD)

### 4.1 Fronteiras de Confiança (Trust Boundaries)
- **TB-01 (Internet / Rede Não Confiável):** Fronteira entre o navegador do usuário final (Aluno, Professor, Coordenador, Avaliador externo) e a infraestrutura do sistema.
- **TB-02 (Perímetro DMZ / API Gateway):** Fronteira entre o Frontend (Next.js) e a Web API (.NET 8).
- **TB-03 (Rede Interna de Serviços):** Comunicação entre a Web API e o PostgreSQL, MinIO e Hangfire.
- **TB-04 (Integrações com Terceiros):** Comunicação da Web API com Provedor Gov.br (OAuth2/OIDC) e Servidor SMTP.
- **TB-05 (Rede de Observabilidade):** Tráfego de telemetria coletado por Prometheus, Loki e Grafana.

### 4.2 Diagrama de Fluxo de Dados (DFD) - Nível 1

>  **Artefatos OWASP Threat Dragon:**
> - Arquivo do modelo Threat Dragon v2: [`docs/threat-dragon-gestao-tccs.json`](threat-dragon-gestao-tccs.json)
> - Diagrama visual exportado em SVG: [`docs/threat-dragon-diagram.svg`](threat-dragon-diagram.svg)

```mermaid
flowchart TB
    subgraph TB01["Fronteira de Confiança TB-01: Domínio Público / Clientes"]
        UserStudent["Aluno / Autor"]
        UserAdvisor["Orientador / Coorientador"]
        UserCoordinator["Coordenador de Curso"]
        UserBanking["Avaliador de Banca"]
        Attacker["Atacante Externo / Não Autenticado"]
    end

    subgraph TB02["Fronteira de Confiança TB-02: Camada de Apresentação & API"]
        Frontend["Frontend Web\n(Next.js / React)"]
        API["Backend Web API\n(ASP.NET Core 8)"]
        SecurityMiddleware["Middlewares de Segurança\n(HSTS, CSP, CORS, JWT Auth)"]
    end

    subgraph TB03["Fronteira de Confiança TB-03: Camada de Armazenamento e Fila"]
        Postgres[(Banco de Dados\nPostgreSQL 16)]
        Minio[(Object Storage\nMinIO / S3)]
        HangfireWorkers["Fila de Jobs\nHangfire"]
    end

    subgraph TB04["Fronteira de Confiança TB-04: Serviços Externos"]
        GovBr["Gov.br\n(Autenticação e Assinatura)"]
        SMTPServer["Servidor SMTP\n(Envio de Notificações / Códigos)"]
    end

    subgraph TB05["Fronteira de Confiança TB-05: Observabilidade"]
        Prometheus["Prometheus\n(Métricas)"]
        Loki["Loki & Tempo\n(Logs e Traces)"]
        Grafana["Grafana Dashboard"]
    end

    UserStudent -->|HTTPS: Navegação e Submissão| Frontend
    UserAdvisor -->|HTTPS: Avaliação e Pareceres| Frontend
    UserCoordinator -->|HTTPS: Gestão de Cursos e TCCs| Frontend
    UserBanking -->|HTTPS: Validação de Apresentação| Frontend
    Attacker -.->|Tentativas de Injeção / Força Bruta| Frontend
    Attacker -.->|Revisão de APIs Públicas| API

    Frontend -->|HTTPS / REST API + JWT Bearer| SecurityMiddleware
    SecurityMiddleware --> API

    API -->|Npgsql / Conexão SQL com Parâmetros| Postgres
    API -->|MinIO SDK / S3 API| Minio
    API -->|Enfileiramento de Tarefas| HangfireWorkers
    HangfireWorkers -->|Execução em Background| Postgres

    API -->|OAuth2 / OIDC Authorization Code| GovBr
    API -->|TLS: Envio de E-mails e Códigos| SMTPServer

    API -.->|Telemetria / Scraping| Prometheus
    API -.->|Logs Estruturados| Loki
    Prometheus --> Grafana
    Loki --> Grafana
```

---

## 5. Análise de Superfície de Ataque e Perfis de Ameaça (Threat Personas)

| Perfil de Ameaça | Motivação | Nível de Acesso Inicial | Habilidade Técnica | Vetores Principais |
| :--- | :--- | :--- | :--- | :--- |
| **Aluno Mal-intencionado (Insider Privilégio Baixo)** | Obter aprovação indevida, burlar prazos, alterar notas ou forjar assinaturas de atas. | Autenticado (Perfil `STUDENT`) | Média | IDOR/BOLA nas rotas de assinatura (`/api/Signature`), envio de PDFs falsificados, adulteração de parâmetros de TCCs alheios. |
| **Membro da Banca / Docente Não Autorizado** | Assinar atas de TCCs nos quais não possui designação, visualizar trabalhos sob sigilo prévio. | Autenticado (Perfil `BANKING` / `ADVISOR`) | Média | Manipulação de identificadores em requisições de download de monografias ou aprovações indevidas. |
| **Atacante Externo Oportunista** | Roubo de dados pessoais para phishing/engenharia social, indisponibilização do portal. | Nenhum (Não autenticado) | Média a Alta | Enumeração de e-mails via `/api/User/email`, força bruta de códigos de acesso em `/api/AccessCode/verify`, DoS por envio de arquivos gigantescos. |
| **Atacante Avançado (Cibercriminoso)** | Sequestro de dados (Ransomware), espionagem de pesquisas acadêmicas, adulteração massiva de registros. | Nenhum ou Credencial Comprometida | Alta | Exploração de falhas em bibliotecas de terceiros (ex: parsers PDF), injeção em banco, vazamento de credenciais do `.env`. |

---

## 6. Mapeamento Sistemático de Ameaças (STRIDE)

A análise aprofundada do código-fonte e da arquitetura do repositório identificou as seguintes vulnerabilidades e cenários de ameaça:

### 6.1 [S] Spoofing (Falsificação de Identidade)

#### AMEAÇA S-01: Falsificação de Assinatura por IDOR/BOLA na Rota de Assinatura
- **Componente Afetado:** `SignatureController.cs` e `SignSignatureUseCase.cs`.
- **Cenário:** O endpoint `POST /api/Signature` recebe no formulário multipart o parâmetro `data.UserId`. O controller passa esse valor diretamente para o caso de uso sem verificar se o `data.UserId` corresponde ao identificador do usuário autenticado no token JWT (`User.FindFirst("userId")`). Um aluno pode submeter um formulário com o `UserId` de seu orientador ou membro da banca.
- **Vulnerabilidade Associada:** CWE-639 / OWASP API1:2023 - Broken Object Level Authorization.
- **Impacto:** Falsificação de assinatura acadêmica, aprovação ilegítima de TCCs.

#### AMEAÇA S-02: Validação Superficial de Assinatura em PDF
- **Componente Afetado:** `SignSignatureUseCase.IsValidFile()`.
- **Cenário:** A validação atual utiliza `signUtil.GetSignatureNames().Count > 0` da biblioteca iText. Ela apenas afere se há **qualquer** campo de assinatura no arquivo PDF, sem validar a cadeia criptográfica ICP-Brasil, sem verificar validade de certificados (CRL/OCSP) e sem averiguar se o certificado bate com o CPF/Nome do usuário logado. Qualquer PDF assinado com certificado autoassinado inválido é aceito como autêntico.
- **Vulnerabilidade Associada:** CWE-295 / CWE-347 - Improper Certificate / Signature Verification.
- **Impacto:** Submissão de documentos juridicamente nulos, comprometimento de todo o valor legal do TCC.

#### AMEAÇA S-03: Falsificação de Token JWT por Configuração Insegura
- **Componente Afetado:** `AuthenticationExtension.cs`.
- **Cenário:** O método `AddJwtBearer` define `ValidateIssuer = false`, `ValidateAudience = false` e `RequireHttpsMetadata = false`. Além disso, a chave secreta de assinatura é simétrica e possui valor padrão facilmente adivinhável em ambientes de teste. Se um atacante obtiver ou forjar um token com mesma chave sem validação de emissor, o backend aceitará como legítimo.
- **Vulnerabilidade Associada:** CWE-287 - Improper Authentication.
- **Impacto:** Falsificação de qualquer identidade no sistema (incluindo perfil `ADMIN`).

---

### 6.2 [T] Tampering (Adulteração de Dados)

#### AMEAÇA T-01: Sobrescrita ou Adulteração de Arquivos no MinIO
- **Componente Afetado:** `MinioGateway.cs` e `SignSignatureUseCase.cs`.
- **Cenário:** O arquivo é enviado com o nome baseado em `document.FileName`. Se a convenção de nomenclatura for previsível e não utilizar nomes criptograficamente aleatórios (UUIDv4) ou se os hashes SHA-256 do arquivo original e assinado não forem validados e versionados com bloqueio de escrita (WORM / Object Locking), documentos podem ser substituídos indevidamente.
- **Vulnerabilidade Associada:** CWE-73 - External Control of File Name or Path.
- **Impacto:** Substituição do trabalho acadêmico original por conteúdo falso ou adulterado.

#### AMEAÇA T-02: Comunicação Sem Criptografia Interna com MinIO
- **Componente Afetado:** `MinioExtension.cs`.
- **Cenário:** O cliente MinIO é instanciado com `.WithSSL(false)`. Caso os containers trafeguem por uma rede compartilhada ou exposta, um atacante na mesma rede pode realizar man-in-the-middle (MitM) e alterar o tráfego de submissão de arquivos.
- **Vulnerabilidade Associada:** CWE-319 - Cleartext Transmission of Sensitive Information.
- **Impacto:** Interceptação e alteração de documentos acadêmicos em trânsito.

---

### 6.3 [R] Repudiation (Repúdio)

#### AMEAÇA R-01: Ausência de Trilha de Auditoria com Carimbo do Tempo (Timestamp) Confiável
- **Componente Afetado:** `Signature.cs`, `Tcc.cs`, `LogMiddleware.cs`.
- **Cenário:** A entidade `Signature` armazena apenas a data local do servidor de aplicação. Não há carimbo do tempo provido por Autoridade de Carimbo do Tempo (ACT) credenciada pela ICP-Brasil, nem registro imutável com hash criptográfico do documento no instante da assinatura. Um docente ou aluno pode alegar que não realizou a assinatura ou que o arquivo foi assinado fora do prazo regulamentar.
- **Vulnerabilidade Associada:** CWE-778 - Insufficient Logging.
- **Impacto:** Insegurança jurídica em disputas acadêmicas e anulação de bancas.

#### AMEAÇA R-02: Falta de Registro de Contexto em Ações Críticas
- **Componente Afetado:** `LogMiddleware.cs`.
- **Cenário:** Logs de requisições registram verbo e caminho, mas não consolidam em uma tabela de auditoria formal o endereço IP real de origem, fingerprint do navegador e o identificador único da sessão para eventos de aprovação, reprovação ou cancelamento de TCC.
- **Vulnerabilidade Associada:** CWE-778 - Insufficient Logging.
- **Impacto:** Impossibilidade de responsabilização e auditoria forense.

---

### 6.4 [I] Information Disclosure (Vazamento de Informações)

#### AMEAÇA I-01: Enumeração Pública de Usuários e Coleta de PII (Violação LGPD)
- **Componente Afetado:** `UserController.FindUserByEmail()`.
- **Cenário:** O endpoint `GET /api/User/email?email=...` está configurado sem o atributo `[Authorize]` e sem limitação de taxa. Qualquer pessoa não autenticada na internet pode consultar e-mails e obter o nome completo, perfil de acesso, campus e dados associados de qualquer aluno ou servidor da instituição.
- **Vulnerabilidade Associada:** CWE-200 / CWE-284 - Improper Access Control / Information Exposure.
- **Impacto:** Vazamento de dados pessoais (violação dos Artigos 46 e 47 da LGPD), viabilização de campanhas massivas de phishing institucional direcionado (spear-phishing).

#### AMEAÇA I-02: Consulta Indevida de Usuários por ID (IDOR)
- **Componente Afetado:** `UserController.FindById()`.
- **Cenário:** O endpoint `GET /api/User/{userId}` requer autenticação (`[Authorize]`), mas não valida autorização baseada em objeto. Qualquer usuário logado (ex: um aluno) pode iterar IDs (`/1`, `/2`, `/3`) e visualizar dados cadastrais restritos de outros alunos e professores.
- **Vulnerabilidade Associada:** CWE-639 - Authorization Bypass Through User-Controlled Key.
- **Impacto:** Exposição de dados de contato e dados acadêmicos confidenciais.

#### AMEAÇA I-03: Exposição de Portas de Bancos e Serviços de Gestão
- **Componente Afetado:** `docker-compose-prod.yml` / `docker-compose-development.yml`.
- **Cenário:** Mapeamento direto de portas de serviços internos para o host: PostgreSQL (`5432`), MinIO Console (`9001`), Grafana (`3001`), Prometheus (`9090`), Loki (`3100`). Se o firewall do servidor não restringir, estes serviços ficam expostos à internet pública.
- **Vulnerabilidade Associada:** CWE-16 - Configuration.
- **Impacto:** Ataques diretos de força bruta contra banco e painéis de telemetria.

---

### 6.5 [D] Denial of Service (Negação de Serviço)

#### AMEAÇA D-01: Ausência de Rate Limiting em Endpoints de Autenticação e Códigos de Acesso
- **Componente Afetado:** `AuthController.cs`, `AccessCodeController.cs`.
- **Cenário:** Os endpoints `POST /api/Auth/login`, `POST /api/AccessCode/verify` e `POST /api/AccessCode/resend` não possuem limitação de requisições por IP ou por conta. Um invasor pode disparar ataques de força bruta contra senhas ou códigos de verificação de 6 dígitos, além de exaurir a quota de e-mails do servidor SMTP institucional via requisições contínuas de reenvio.
- **Vulnerabilidade Associada:** CWE-307 - Improper Restriction of Excessive Authentication Attempts.
- **Impacto:** Bloqueio do serviço de e-mails, comprometimento de contas por força bruta e indisponibilidade do backend por consumo excessivo de CPU/threads.

#### AMEAÇA D-02: Esgotamento de Armazenamento e Memória por Envio de Arquivos
- **Componente Afetado:** `SignatureController.SignSignature()` / `TccController.cs`.
- **Cenário:** Embora haja checagem de tamanho no caso de uso (`data.FileSize > 5`), a leitura inicial do stream `fileStream.ReadAsync(fileBuffer, ...)` aloca memória no heap do servidor antes do descarte. Múltiplos uploads concorrentes de arquivos maliciosos ou descompressão maliciosa de PDFs estruturados de forma anômala podem causar esgotamento de memória (Out-Of-Memory - OOM) e colapso do processo .NET.
- **Vulnerabilidade Associada:** CWE-400 - Uncontrolled Resource Consumption.
- **Impacto:** Queda do serviço e negação de serviço para todos os usuários legítimos.

---

### 6.6 [E] Elevation of Privilege (Elevação de Privilégio)

#### AMEAÇA E-01: Criação e Associação Não Autorizada de TCCs entre Cursos Distintos
- **Componente Afetado:** `TccController.Create()` e `CampiCourseId`.
- **Cenário:** Caso os endpoints de alteração e inclusão de participantes (`UserTcc`) não validem se o usuário executor possui vínculo de coordenação com o `CampiCourse` específico do TCC em questão, um docente ou coordenador de um campus poderia intervir em TCCs de outro campus/curso.
- **Vulnerabilidade Associada:** CWE-285 - Improper Authorization.
- **Impacto:** Quebra do isolamento multitenancy entre cursos e campi da instituição.

---

## 7. Matriz Quantitativa de Riscos (DREAD)

Os critérios adotados variam de 1 (mínimo) a 10 (máximo):
- **Severidade Crítica:** Score $\ge 8.0$
- **Severidade Alta:** Score entre $6.5$ e $7.9$
- **Severidade Média:** Score entre $4.0$ e $6.4$
- **Severidade Baixa:** Score $< 4.0$

| Código | Ameaça | D | R | E | A | D | Score DREAD | Severidade |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **S-01** | Falsificação de assinatura via IDOR em `/api/Signature` | 9 | 9 | 8 | 8 | 9 | **8.6** | 🔴 **CRÍTICA** |
| **S-02** | Aceitação de certificados inválidos/autoassinados em PDFs | 9 | 9 | 8 | 9 | 8 | **8.6** | 🔴 **CRÍTICA** |
| **I-01** | Enumeração e vazamento público de PII via `/api/User/email` | 7 | 10 | 10 | 9 | 10 | **8.6** | 🔴 **CRÍTICA** |
| **S-03** | Configuração permissiva de JWT (Issuer/Audience desabilitados) | 9 | 8 | 6 | 9 | 7 | **7.8** | 🟠 **ALTA** |
| **D-01** | Força bruta e DoS por ausência de Rate Limiting nos logins/códigos | 7 | 9 | 9 | 7 | 8 | **7.8** | 🟠 **ALTA** |
| **I-02** | Consulta indiscriminada de usuários por ID (`/api/User/{id}`) | 6 | 9 | 8 | 7 | 8 | **7.6** | 🟠 **ALTA** |
| **T-01** | Adulteração e sobrescrita de PDFs no MinIO sem verificação de hash | 8 | 7 | 6 | 7 | 6 | **6.8** | 🟠 **ALTA** |
| **D-02** | Esgotamento de recursos por uploads concorrentes de arquivos | 7 | 8 | 6 | 8 | 5 | **6.8** | 🟠 **ALTA** |
| **E-01** | Falta de segregação estrita por Campus/Curso em operações de TCC | 7 | 6 | 6 | 6 | 6 | **6.2** | 🟡 **MÉDIA** |
| **R-01** | Ausência de carimbo de tempo ICP-Brasil e log forense completo | 6 | 7 | 5 | 7 | 5 | **6.0** | 🟡 **MÉDIA** |
| **T-02** | Tráfego interno MinIO sem SSL/TLS ativado | 6 | 6 | 4 | 6 | 5 | **5.4** | 🟡 **MÉDIA** |
| **I-03** | Portas administrativas do banco/MinIO expostas no host | 8 | 5 | 5 | 4 | 5 | **5.4** | 🟡 **MÉDIA** |

---

## 8. Mapeamento de Conformidade (OWASP Top 10:2021 & LGPD)

| Item da Norma | Ameaça Mapeada no Sistema | Impacto Legal / Técnico | Ação Exigida |
| :--- | :--- | :--- | :--- |
| **OWASP A01:2021 - Broken Access Control** | S-01, I-02, E-01 | Permissão indevida para assinar e ler dados alheios. | Amarrar dados da requisição com a identidade do JWT e validar permissões por perfil e campus. |
| **OWASP A02:2021 - Cryptographic Failures** | S-03, T-02 | Chaves fracas e falta de SSL em canais internos. | Utilizar segredos robustos via cofre e forçar TLS ponta a ponta. |
| **OWASP A04:2021 - Insecure Design** | D-01, S-02 | Falta de proteção contra força bruta e ausência de verificação da cadeia de certificados ICP-Brasil. | Implementar Rate Limiter no .NET 8 e validar certificados contra raiz ICP-Brasil. |
| **OWASP A07:2021 - Identification and Auth Failures** | S-01, S-03, D-01 | Vulnerabilidade em autenticação e gestão de sessão. | Validar Issuer/Audience e vincular tokens unívocos à sessão. |
| **OWASP A09:2021 - Security Logging & Monitoring** | R-01, R-02 | Falha em rastrear percurso de assinaturas. | Logs imutáveis com IP, User-Agent e Hash do arquivo. |
| **LGPD Art. 46 / 47 (Segurança e Sigilo)** | I-01, I-02 | Vazamento de dados de alunos e servidores. | Fechar endpoints públicos de busca de dados pessoais; implementar princípio do menor privilégio. |
| **LGPD Art. 48 (Comunicação de Incidentes)** | I-01 | Notificação compulsória à ANPD em caso de vazamento. | Monitoramento ativo contra scraping e raspagem de dados. |

---

## 9. Plano de Ação e Diretrizes Técnicas de Mitigação (Actionable Countermeasures)

### 9.1 Correção Imediata: Eliminação de BOLA/IDOR na Rota de Assinatura (S-01)
**Problema:** O cliente envia `data.UserId` pelo corpo do formulário.
**Mitigação recomendada:**
No `SignatureController.cs`, obter o identificador do usuário diretamente do token JWT seguro e injetá-lo no DTO:

```csharp
[Authorize]
[HttpPost]
public async Task<ActionResult<MessageSuccessResponseModel>> SignSignature(
    [FromForm] SignSignatureInputModel data,
    [FromServices] SignSignatureUseCase signSignatureUseCase)
{
    // Obter o ID do usuário diretamente das claims autenticadas
    var userIdClaim = User.FindFirst("userId")?.Value;
    if (string.IsNullOrEmpty(userIdClaim) || !long.TryParse(userIdClaim, out var authenticatedUserId))
    {
        return Unauthorized(new { message = "Identificador de usuário não encontrado no token." });
    }

    // Ignorar qualquer UserId enviado pelo cliente no formulário
    var dto = new SignSignatureDTO(
        data.TccId,
        data.DocumentId,
        authenticatedUserId, // Identidade autenticada obrigatória
        fileBuffer,
        ...
    );
    ...
}
```

### 9.2 Correção Imediata: Proteção de Dados Pessoais (LGPD - I-01 e I-02)
**Problema:** Endpoint `GET /api/User/email` público e `GET /api/User/{userId}` sem checagem de propriedade.
**Mitigação recomendada:**
1. Adicionar `[Authorize(Roles = "ADMIN, COORDINATOR, SUPERVISOR")]` em `FindUserByEmail`. Não permitir consulta aberta à base de usuários por qualquer cliente anônimo.
2. Em `FindById`, validar se o usuário solicitante possui perfil administrativo OU se o `userId` requisitado é idêntico ao seu próprio `authenticatedUserId`.

### 9.3 Correção Criptográfica: Endurecimento da Validação do JWT (S-03)
**Problema:** Configuração desabilitando checagem de emissor e audiência.
**Mitigação recomendada:**
Em `AuthenticationExtension.cs`:

```csharp
options.TokenValidationParameters = new TokenValidationParameters()
{
    ValidateIssuerSigningKey = true,
    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(key!)),
    ValidateLifetime = true,
    ClockSkew = TimeSpan.Zero,
    ValidateIssuer = true,
    ValidIssuer = configuration.GetValue<string>("JWT_SETTINGS:ISSUER") ?? "gestao-tccs-api",
    ValidateAudience = true,
    ValidAudience = configuration.GetValue<string>("JWT_SETTINGS:AUDIENCE") ?? "gestao-tccs-frontend"
};
```

### 9.4 Prevenção contra DoS e Força Bruta: Rate Limiter Nativo do .NET 8 (D-01)
**Problema:** Ausência de controle de frequência de requisições.
**Mitigação recomendada:**
Configurar o middleware de Rate Limiting do ASP.NET Core no `Program.cs`:

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    
    // Limite rigoroso para autenticação e códigos de acesso
    options.AddFixedWindowLimiter("AuthLimiter", opt =>
    {
        opt.PermitLimit = 5;
        opt.Window = TimeSpan.FromMinutes(1);
        opt.QueueLimit = 0;
    });

    // Limite geral para a API
    options.AddSlidingWindowLimiter("GeneralLimiter", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
        opt.SegmentsPerWindow = 4;
    });
});

// No pipeline de middlewares:
app.UseRateLimiter();
```
E anotar os endpoints de autenticação com `[EnableRateLimiting("AuthLimiter")]`.

### 9.5 Integridade de Arquivos e Armazenamento Confiável (T-01 e S-02)
**Mitigação recomendada:**
1. **Nomeação de Objetos com UUIDv4:** Gerar chaves aleatórias para o MinIO (ex: `documentos/{tccId}/{uuid}-{hashOriginal}.pdf`) para evitar colisões e sobrescritas.
2. **Cálculo de Hash SHA-256:** Calcular e persistir o hash criptográfico SHA-256 no banco relacional tanto no upload inicial quanto na submissão de cada assinatura.
3. **Validação Rigorosa de Assinatura Digital:** Integrar serviço de conferência de assinatura ICP-Brasil / Gov.br ou validar certificados contra listas de certificados confiáveis (raiz ICP-Brasil / ITI), checando validade, carimbo de tempo e correspondência do CPF contido no certificado com o CPF cadastrado do usuário.

### 9.6 Endurecimento de Infraestrutura Docker (I-03 e T-02)
**Mitigação recomendada:**
No ambiente de produção (`docker-compose-prod.yml`):
1. **Não expor portas internas no host:** Remover a exposição de portas dos serviços PostgreSQL (`5432:5432`), MinIO (`9000:9000`, `9001:9001`), Prometheus (`9090`) e Loki (`3100`). Eles devem comunicar-se exclusivamente através da rede de ponte interna (`internal_network`) do Docker.
2. **Reverse Proxy com TLS:** Expor para o mundo externo somente as portas `80` e `443` por meio de um proxy reverso (Nginx, Traefik ou Caddy) com terminação TLS e certificados válidos.

---

## 10. Roadmap de Segurança e Próximos Passos (AppSec Governance)

```mermaid
gantt
    title Cronograma de Implementação das Mitigações de Segurança
    dateFormat  YYYY-MM-DD
    section Fase 1 (Imediata)
    Correção de IDOR na rota de assinatura (S-01)          :active, p1, 2026-09-17, 3d
    Restrição de privacidade em rotas de usuário (I-01)    :active, p2, 2026-09-17, 2d
    Ativação de Rate Limiting no .NET 8 (D-01)              :active, p3, 2026-09-18, 2d
    section Fase 2 (Curto Prazo)
    Endurecimento de validação JWT (S-03)                   :p4, 2026-09-20, 3d
    Cálculo de Hash SHA-256 e UUIDs no MinIO (T-01)        :p5, 2026-09-21, 4d
    Fechamento de portas do Docker Compose em produção (I-03):p6, 2026-09-22, 2d
    section Fase 3 (Médio Prazo)
    Validador de Cadeia ICP-Brasil / Assinatura Gov.br (S-02):p7, 2026-09-25, 7d
    Pipeline de DevSecOps (SAST Semgrep/SonarQube + Trivy)  :p8, 2026-10-02, 5d
    Auditoria e Logs de Não-Repúdio com Carimbo de Tempo    :p9, 2026-10-07, 6d
```

### Indicadores de Eficácia de Segurança (KPIs)
1. **Taxa de Resolução de Vulnerabilidades Críticas:** 100% das falhas DREAD $\ge 8.0$ mitigadas antes do lançamento em produção.
2. **Cobertura de Testes de Segurança:** Inclusão de testes unitários e de integração validando negação de acesso não autorizado (`401 Unauthorized` e `403 Forbidden`) para cada rota da API.
3. **Scan Contínuo:** Verificação automatizada de vulnerabilidades em dependências (Dependabot / NuGet Audit) em cada Pull Request na branch `develop`.