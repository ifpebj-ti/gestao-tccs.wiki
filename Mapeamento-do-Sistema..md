# Gradus Flow — Mapeamento do Sistema

## 1. Visão geral

O **Gradus Flow** é uma plataforma Web integrada desenvolvida para automatizar, padronizar e gerenciar o ciclo de vida completo dos Trabalhos de Conclusão de Curso (TCCs) em instituições de ensino técnico e superior, como o Instituto Federal de Pernambuco (IFPE) e o IF Sertão-PE.

O sistema resolve os principais gargalos do processo acadêmico tradicional, tais como:
* Tramitação manual e em papel de termos de compromisso e fichas de acompanhamento.
* Dificuldade no controle de prazos e no acompanhamento das etapas do TCC por coordenadores e orientadores.
* Coleta descentralizada de assinaturas físicas dos envolvidos (estudantes, orientadores, banca e coordenação).
* Ausência de um acervo digital centralizado para armazenamento e consulta dos documentos finais aprovados.

---

## 2. Perfis de usuário

O sistema possui 7 perfis de usuário bem definidos, com papéis e responsabilidades específicas dentro do fluxo acadêmico:

| Perfil | Responsabilidades |
| ------ | ----------------- |
| **ADMIN** | Gestão completa do sistema, cadastramento de usuários, câmpus, cursos, tipos de documentos e supervisão geral. |
| **COORDINATOR** | Gestão dos TCCs e usuários do seu curso/câmpus, acompanhamento de etapas, aprovação de solicitações e emissão de relatórios. |
| **SUPERVISOR** | Supervisão técnica e administrativa do fluxo de TCCs no âmbito do câmpus. |
| **ADVISOR** | Cadastro de propostas de TCC, acompanhamento do desenvolvimento do orientando, vinculação de banca e assinatura de anexos. |
| **STUDENT** | Autocadastro via código de acesso, acompanhamento do progresso do TCC, assinatura de anexos e solicitação de cancelamento. |
| **BANKING** | Avaliação do trabalho escrito e da apresentação oral do TCC, com preenchimento e assinatura da Ficha Avaliativa. |
| **LIBRARY** | Consulta ao acervo de TCCs em andamento e concluídos, e recebimento do Termo de Entrega Final para publicação. |

---

## 3. Módulos do sistema

### 3.1 Autenticação e acesso
* **Login Stateless via JWT**: Autenticação por e-mail e senha com geração de token JWT Bearer contendo claims de identificação, curso e perfis.
* **Primeiro Acesso e Ativação**: Fluxo para validação de e-mail do estudante através de código de verificação temporário gerado no backend (`AccessCodes`).
* **Autocadastro de Estudantes**: Registro dos dados pessoais e acadêmicos do aluno vinculado ao código de acesso ativado.
* **Recuperação e Alteração de Senha**: Funcionalidades para troca de senha obrigatória (para contas com senha padrão ou de teste) e redefinição via e-mail.

### 3.2 Gestão de TCCs
* **Cadastro de Propostas**: Abertura de novos TCCs indicando título, resumo, curso, orientador, coorientador e estudante(s) convidado(s).
* **Filtros e Consultas Avançadas**: Pesquisa de TCCs por status (`IN_PROGRESS`, `COMPLETED`, `CANCELED`), curso, aluno ou orientador.
* **Acompanhamento de Etapas**: Visualização do progresso do trabalho em 5 etapas sequenciais.
* **Cancelamento de TCC**: Fluxo formal onde o estudante solicita o cancelamento justificando o motivo, sujeito à aprovação da coordenação ou orientador.

### 3.3 Documentos
* **Anexos Institucionais**: Suporte aos formulários padronizados do instituto (ANEXO I a ANEXO VIII).
* **Armazenamento Seguro em Object Storage (MinIO)**: Os arquivos PDF gerados e assinados são armazenados no MinIO em buckets dedicados.
* **Modalidades de Assinatura (`MethodSignature`)**:
  * `ONLY_DOCS`: O usuário faz o upload direto do documento PDF pré-assinado externamente.
  * `NOT_ONLY_DOCS`: O documento é gerado ou preenchido na própria plataforma para assinatura digital.
* **Download e Compactação**: Download individual de arquivos em streaming com URLs pré-assinadas temporárias (60 segundos) ou download do pacote completo do TCC compactado em formato ZIP.

### 3.4 Assinaturas
* **Central de Pendências**: Painel unificado exibindo os documentos que aguardam a assinatura do usuário logado.
* **Assinatura Digital**: Registro da assinatura vinculando usuário, perfil, documento e timestamp (`Signatures`).
* **Regras de Assinatura por Perfil**: Mapeamento que restringe quais perfis podem assinar cada tipo de documento (`documentType_profile`).

### 3.5 Bancas e defesa
* **Vinculação de Banca Examinadora**: Indicação dos docentes/avaliadores que compõem a banca de defesa.
* **Agendamento de Defesa**: Definição da data, horário e localização (sala física ou link de reunião online).
* **Ficha Avaliativa (ANEXO IV)**: Preenchimento das notas e assinatura pelos membros da banca durante ou após a apresentação pública.

### 3.6 Comunicação
* **Notificações por E-mail**: Envio automático de mensagens contendo convites para TCC, códigos de acesso e detalhes do agendamento de defesa.
* **Processamento Agendado (Hangfire)**: Tarefas em segundo plano para reenvio periódico de convites pendentes e lembretes de assinaturas.

---

## 4. Fluxo geral do TCC

O ciclo de vida de um TCC no Gradus Flow evolui através de 5 etapas principais (`StepTccType`) e 3 status possíveis (`StatusTccType`):

```mermaid
flowchart LR
    E1["1. Cadastro de Proposta"] --> E2["2. Início e Organização"]
    E2 --> E3["3. Desenvolvimento"]
    E3 --> E4["4. Preparação para Defesa"]
    E4 --> E5["5. Apresentação e Avaliação"]
    
    E5 -->|Aprovado| Concluido[("Status: COMPLETED")]
    E1 -.->|Solicitado e Aprovado| Cancelado[("Status: CANCELED")]
    E2 -.->|Solicitado e Aprovado| Cancelado
    E3 -.->|Solicitado e Aprovado| Cancelado
```

### Detalhamento das Etapas:
1. **Cadastro de Proposta (`PROPOSAL_REGISTRATION`)**: Cadastro dos dados iniciais do trabalho pelo orientador ou coordenação e aceite dos convites pelos estudantes.
2. **Início e Organização (`START_AND_ORGANIZATION`)**: Assinatura do Termo de Compromisso de Orientação (ANEXO I ou II) e do Termo do Orientando (ANEXO VI).
3. **Desenvolvimento e Acompanhamento (`DEVELOPMENT_AND_MONITORING`)**: Registro do Cronograma de Encontros (ANEXO III) e da Ficha de Acompanhamento (ANEXO VII).
4. **Preparação para Apresentação (`PREPARATION_FOR_PRESENTATION`)**: Emissão do Termo de Entrega para Apresentação Pública (ANEXO VIII), vinculação da banca e agendamento da defesa.
5. **Apresentação e Avaliação (`PRESENTATION_AND_EVALUATION`)**: Realização da defesa pública, preenchimento da Ficha Avaliativa (ANEXO IV), consolidação da nota final e transição para o status `COMPLETED`.

---

## 5. Fluxos por perfil

### Aluno
* Recebe o convite para integrar a proposta de TCC por e-mail ou código.
* Valida seu e-mail na tela de primeiro acesso e realiza seu autocadastro.
* Acompanha o status do trabalho e a linha do tempo das 6 etapas no seu painel exclusivo (`/myTCC`).
* Assina digitalmente os termos e fichas pendentes na central de assinaturas.
* Solicita o cancelamento justificado do TCC, se necessário.

### Orientador
* Cria a proposta de TCC vinculando aluno(s), coorientador e curso.
* Define o cronograma de encontros e acompanha o desenvolvimento do estudante.
* Vincula os membros da banca examinadora ao TCC.
* Realiza o agendamento da data, hora e local/link da defesa.
* Assina os anexos de orientação e valida o progresso das etapas.

### Coordenação / Supervisor / Admin
* Cadastra novos usuários, professores, alunos e disciplinas.
* Consulta todos os TCCs do câmpus com filtros avançados.
* Analisa e aprova solicitações de cancelamento de TCC.
* Emite notificações e acompanha o cumprimento dos prazos institucionais.

### Banca Examinadora
* Recebe notificações e dados do agendamento da defesa.
* Acesse o TCC em andamento para leitura do documento escrito.
* Avalia a apresentação oral e assina a Ficha Avaliativa (ANEXO IV).

### Biblioteca
* Consulta o acervo de TCCs concluídos do sistema.
* Verifica a entrega da versão final aprovada acompanhada do Termo de Entrega.

---

## 6. Fluxo de documentos

```mermaid
flowchart TD
    Template["Template HTML / Scriban"] --> Render["Renderização de Dados"]
    Render --> PDF["Geração do PDF (iText / PDFSharp)"]
    PDF --> MinIO["Upload para Object Storage (MinIO)"]
    MinIO --> Reg["Registro em Database (Documents)"]
    Reg --> Presigned["Geração de URL Pré-assinada (60s)"]
    Presigned --> UserDownload["Download em Streaming / Pacote ZIP"]
```

1. **Criação e Renderização**: O sistema utiliza a biblioteca Scriban para injetar dados do TCC e dos participantes nos templates HTML institucionais.
2. **Conversão para PDF**: O HTML renderizado é convertido em documento PDF utilizando as ferramentas iText e PDFSharp.
3. **Persistência no MinIO**: O arquivo PDF gerado é enviado para o servidor de armazenamento de objetos MinIO (`MinioGateway`) sob um identificador único (`MinioFileName`).
4. **Download e Acesso**: O acesso aos documentos é feito mediante validação de autorização. O sistema gera URLs pré-assinadas com tempo de expiração de 60 segundos para visualização segura ou disponibiliza o arquivo compactado em ZIP com todos os anexos do TCC.

---

## 7. Fluxo de assinaturas

1. **Identificação de Pendência**: Quando uma etapa exige documento, o sistema cria registros em `Signatures` com estado pendente para os perfis autorizados em `documentType_profile`.
2. **Notificação de Assinatura**: O usuário visualiza a pendência no seu painel ou recebe lembrete por e-mail disparado pelo job agendado do Hangfire.
3. **Modalidade de Assinatura**:
   * Para `NOT_ONLY_DOCS`: O usuário visualiza o formulário/documento na plataforma e confirma a assinatura com suas credenciais.
   * Para `ONLY_DOCS`: O usuário faz o upload do arquivo PDF assinado.
4. **Registro e Atualização**: O sistema registra a data/hora exata (`SignatureDate`), associa ao usuário e atualiza a ordem de assinatura (`SignatureOrder`). Quando todas as assinaturas exigidas são coletadas, o TCC avança para a próxima etapa.

---

## 8. Fluxo de orientações

1. **Vínculo Orientador-Aluno**: Criado durante a abertura da proposta de TCC na tabela `UserTccs`.
2. **Cronograma de Encontros**: O orientador e o estudante registram as datas e metas de encontros no ANEXO III.
3. **Ficha de Acompanhamento**: O progresso das atividades é registrado periodicamente no ANEXO VII para acompanhamento da coordenação.

---

## 9. Avaliações e bancas

1. **Composição da Banca**: O orientador ou coordenação vincula os docentes avaliadores via endpoint `POST /Tcc/banking`.
2. **Agendamento**: Cadastra-se a data, horário e sala/link via `POST /Tcc/schedule`. O sistema dispara e-mails automáticos com os dados da defesa para todos os envolvidos.
3. **Avaliação**: Durante a defesa, os membros da banca acessam o sistema, atribuem as notas e assinam a Ficha Avaliativa (ANEXO IV).

---

## 10. Comunicação

O módulo de comunicação engloba:
* **Envio de E-mails via SMTP (`EmailGateway`)**: Envio de mensagens formatadas via templates HTML Scriban para:
  * Convite de integrantes para o TCC.
  * Envio de código de verificação para primeiro acesso e recuperação de senha.
  * Notificação de agendamento de defesa pública.
* **Tarefas Recorrentes em Segundo Plano (Hangfire)**: Três tarefas agendadas são executadas diariamente às 05:00 AM (`0 5 * * *`):
  * `resend-invite-tcc`: Reenvia convites de TCC que continuam pendentes.
  * `send-pending-signatures`: Envia lembretes por e-mail para usuários com assinaturas pendentes.
  * `remove-filled-pdfs`: Executa a limpeza de arquivos PDF temporários no servidor.

---

## 11. Autenticação e primeiro acesso

```mermaid
flowchart TD
    A["Estudante recebe e-mail de convite"] --> B["Acessa /firstAccess e digita e-mail"]
    B --> C["Insere código de verificação recebido"]
    C --> D["Sistema valida código (AccessCodeUseCase)"]
    D --> E["Redireciona para /newPassword (define senha)"]
    E --> F["Redireciona para /autoRegister (completa cadastro)"]
    F --> G["Conta ativada (Status: ACTIVE) -> Login"]
```

---

## 12. Estados e etapas

A tabela a seguir consolida os enums e estados das entidades do sistema:

| Elemento | Estado | Significado |
| -------- | ------ | ----------- |
| **StatusTccType** | `IN_PROGRESS` | TCC ativo e em fase de desenvolvimento/orientação. |
| **StatusTccType** | `COMPLETED` | TCC finalizado, apresentado, avaliado e aprovado. |
| **StatusTccType** | `CANCELED` | TCC cancelado mediante solicitação e aprovação. |
| **StepTccType** | `PROPOSAL_REGISTRATION` (1) | Etapa 1: Cadastro da proposta e aceite dos convites. |
| **StepTccType** | `START_AND_ORGANIZATION` (2) | Etapa 2: Organização inicial e assinatura dos termos de compromisso. |
| **StepTccType** | `DEVELOPMENT_AND_MONITORING` (3) | Etapa 3: Desenvolvimento do trabalho e registro de encontros. |
| **StepTccType** | `PREPARATION_FOR_PRESENTATION` (4) | Etapa 4: Entrega do texto, agendamento de defesa e montagem da banca. |
| **StepTccType** | `PRESENTATION_AND_EVALUATION` (5) | Etapa 5: Defesa pública, avaliação da banca e conclusão. |
| **UserStatusType** | `ACTIVE` | Conta de usuário ativa com acesso liberado ao sistema. |
| **UserStatusType** | `INACTIVE` | Conta desativada temporariamente ou desligada. |
| **UserStatusType** | `WAITINGFORCONFIRMATION` | Conta aguardando validação de primeiro acesso. |
| **MethoSignatureType** | `ONLY_DOCS` | Exige upload de arquivo PDF previamente assinado. |
| **MethoSignatureType** | `NOT_ONLY_DOCS` | Assinatura digital realizada diretamente na plataforma. |

---

## 13. Relação entre funcionalidades

O diagrama a seguir descreve como os principais componentes do sistema se relacionam:

```mermaid
flowchart TD
    Auth["Módulo de Autenticação (JWT)"] --> Guard["Middleware de Roteamento (RBAC)"]
    Guard --> TccMgmt["Gestão de TCCs (Etapas 1 a 5)"]
    TccMgmt --> DocEngine["Motor de Documentos (Scriban + iText)"]
    DocEngine --> Storage["MinIO Object Storage"]
    TccMgmt --> SigEngine["Central de Assinaturas (Signatures)"]
    TccMgmt --> ScheduleEngine["Módulo de Bancas e Agendamento"]
    ScheduleEngine --> MailSender["Serviço de E-mail (SMTP)"]
    Hangfire["Agendador Hangfire (Cron 05:00)"] --> MailSender
    Hangfire --> SigEngine
```

---

## 14. Guia para manutenção

A tabela abaixo relaciona os módulos funcionais aos respectivos caminhos de arquivo no backend e frontend:

| Funcionalidade | Backend | Frontend |
| -------------- | ------- | -------- |
| Autenticação e Login | `backend/gestaotcc.Application/UseCases/Auth/` | `frontend/src/app/page.tsx` e `src/app/hooks/useLogin.ts` |
| Primeiro Acesso e Código | `backend/gestaotcc.Application/UseCases/AccessCode/` | `frontend/src/app/firstAccess/` e `src/app/autoRegister/` |
| Gestão de Usuários | `backend/gestaotcc.Application/UseCases/User/` | `frontend/src/app/(auth)/users/` e `src/app/hooks/useNewUser.ts` |
| Abertura e Edição de TCC | `backend/gestaotcc.Application/UseCases/Tcc/` | `frontend/src/app/(auth)/newTCC/` e `src/app/hooks/useNewTcc.ts` |
| Assinaturas e Documentos | `backend/gestaotcc.Application/UseCases/Signature/` | `frontend/src/app/(auth)/pendingSignatures/` e `src/app/hooks/useSignaturePage.ts` |
| Agendamento de Banca | `backend/gestaotcc.Application/UseCases/Tcc/CreateScheduleTccUseCase.cs` | `frontend/src/components/tcc-details/ActionPanel.tsx` |
| Configuração de Banco/EF | `backend/gestaotcc.Infra/Database/` | N/A |
| Configuração de Storage | `backend/gestaotcc.Infra/Gateways/MinioGateway.cs` | N/A |
| Configuração de Jobs Cron | `backend/gestaotcc.WebApi/Config/HangfireExtension.cs` | N/A |
| Middleware de Permissões | N/A | `frontend/src/middleware.ts` |

---

## 15. Pontos de atenção

Durante a análise técnica do código, foram identificados os seguintes pontos específicos que exigem atenção em manutenções:

* **Sincronização de Sequences PostgreSQL (`DbInitializer.cs`)**: O código de inicialização executa consultas SQL brutos (`setval`) para sincronizar manualmente as sequences de autoincremento das tabelas `Campi`, `Courses` e `CampiCourses`. Caso novos dados iniciais sejam adicionados via seed, a sincronização de sequência precisa ser mantida.
* **Tempo de Expiração de URLs de Documentos**: Os links pré-assinados gerados para visualização de documentos no MinIO possuem validade de **60 segundos**. Requisições que necessitarem de exibição prolongada devem tratar a renovação do link no cliente.
* **Horário dos Jobs Agendados no Hangfire**: Os jobs recorrentes (`resend-invite-tcc`, `send-pending-signatures`, `remove-filled-pdfs`) estão configurados para rodar impreterivelmente às **05:00 AM** (`0 5 * * *`). Caso a zona horária do servidor onde a aplicação for implantada divirta de UTC/BRT, o horário de execução em produção será impactado.
* **Mapeamento de Enum de Turnos**: No frontend (`src/constants/constants.ts`), há um mapeamento específico (`SHIFT_MAP`) de strings para inteiros para tratar divergências entre a representação textual em consultas GET e o valor numérico esperado na edição/atualização (`PUT`).

---

## 16. Considerações finais

O **Gradus Flow** é um sistema abrangente e bem estruturado, cobrindo com precisão todas as fases do acompanhamento de Trabalhos de Conclusão de Curso. A separação entre regras de negócio no backend em Clean Architecture e a interface reativa no frontend com Next.js App Router proporciona um ambiente sustentável e preparado para evolução.