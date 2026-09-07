# Gradus Flow — Documentação do Backend

## 1. Visão Geral da Arquitetura e Estrutura de Pastas

### 1.1 Arquitetura em Camadas (Clean Architecture / DDD)
O backend do **Gradus Flow** adota os princípios de **Clean Architecture** (Arquitetura Limpa) e **Domain-Driven Design (DDD)**, estabelecendo descomprometimento com frameworks no núcleo de negócio e separação clara de responsabilidades entre 4 projetos de código-fonte principais e 1 projeto de testes unitários:

```text
                  +-----------------------------------+
                  |        gestaotcc.WebApi           |
                  | (Controllers, Middlewares, Config)|
                  +-----------------+-----------------+
                                    |
          +-------------------------+-------------------------+
          |                                                   |
          v                                                   v
+-------------------+                               +-------------------+
|  gestaotcc.Infra  |--------------->---------------+gestaotcc.Application|
|(EF, Minio, Mail)  |                               | (Use Cases, DTOs) |
+---------+---------+                               +---------+---------+
          |                                                   |
          +-------------------------+-------------------------+
                                    |
                                    v
                        +-----------------------+
                        |   gestaotcc.Domain    |
                        | (Entities, Enums, DTO)|
                        +-----------------------+
```

* **`gestaotcc.Domain`**: Camada central do sistema. Contém as Entidades de negócio, Enums, Exceções de Domínio, Utilitários e Objetos de Transferência de Dados (DTOs). Não possui dependência de frameworks externos ou de outros projetos.
* **`gestaotcc.Application`**: Camada de regras de aplicação. Contém os Casos de Uso (Use Cases), as Interfaces de Gateways (`IEmailGateway`, `ITccGateway`, etc.), as Factories para construção de instâncias e Helpers.
* **`gestaotcc.Infra`**: Camada de infraestrutura e acesso a dados. Implementa as interfaces de Gateways definidas na aplicação. Gerencia o contexto do banco de dados PostgreSQL via Entity Framework Core (`AppDbContext`), configurações das tabelas, migrations, rotinas de envio de e-mail (Scriban/SMTP), manipulação de PDFs (iText/PDFSharp), cliente de Object Storage (MinIO) e geradores de tokens JWT.
* **`gestaotcc.WebApi`**: Ponto de entrada HTTP REST da aplicação. Contém os Controllers REST, Middlewares customizados (`GlobalExceptionHandler`, `LogMiddleware`), Validações de entrada (`FluentValidation`), Filtros do Swagger/OpenAPI e a configuração da Injeção de Dependência (`IServiceCollection`).
* **`gestaotcc.Test`**: Projeto contendo suítes de testes unitários focados na validação isolada dos Casos de Uso.

---

### 1.2 Estrutura de Diretórios do Backend

```text
backend/
├── Dockerfile
├── coverlet.runsettings
├── gestaotcc.sln
│
├── gestaotcc.Domain/
│   ├── gestaotcc.Domain.csproj
│   ├── Dtos/                    # DTOs organizados por módulo (AccessCode, Auth, Campi, Email, Home, InfosTcc, Profile, Signature, Tcc, User)
│   ├── Entities/                # Entidades de domínio (AccessCode, Campi, CampiCourse, Course, Document, DocumentType, Profile, Signature, Tcc, TccCancellation, TccInvite, TccSchedule, User, UserTcc)
│   ├── Enums/                   # Enums (CourseType, MethoSignatureType, RoleType, ShiftType, StatusTccType, StepTccType, UserStatusType)
│   ├── Errors/                  # ErrorDetails e SystemErrors
│   ├── Exceptions/              # DomainException
│   └── Utils/                   # UserResponseMethods
│
├── gestaotcc.Application/
│   ├── gestaotcc.Application.csproj
│   ├── Factories/               # AccessCodeFactory, DocumentFactory, EmailFactory, SignatureFactory, TccFactory, UserFactory, etc.
│   ├── Gateways/                # Interfaces dos Gateways (IAppLoggerGateway, IBcryptGateway, ICourseGateway, IDocumentTypeGateway, IEmailGateway, IMinioGateway, ITccGateway, ITokenGateway, IUserGateway)
│   ├── Helpers/                 # PasswordHelper, ProfileHelper
│   └── UseCases/                # Casos de uso organizados por módulo (AccessCode, Auth, Campi, Home, Profile, Signature, Tcc, User)
│
├── gestaotcc.Infra/
│   ├── gestaotcc.Infra.csproj
│   ├── Database/
│   │   ├── AppDbContext.cs
│   │   └── PostgresSql/
│   │       ├── DbInitializer.cs # Seeds iniciais (Perfis, Câmpus, Cursos, Tipos de Documentos, Admin)
│   │       ├── Configuration/   # Mapeamentos IEntityTypeConfiguration do EF Core
│   │       └── Migrations/      # Historico de migrações PostgreSQL
│   └── Gateways/                # Implementações dos Gateways (AppLogger, Bcrypt, Course, DocumentType, Email, IText, Minio, Profile, Tcc, Token, User)
│
├── gestaotcc.WebApi/
│   ├── gestaotcc.WebApi.csproj
│   ├── Program.cs               # Pipeline HTTP e inicialização
│   ├── Config/                  # Extensões IoC (Authentication, Cors, DbContext, Hangfire, Minio, OpenTelemetry, Serilog, Swagger)
│   ├── Controllers/             # Controllers REST (AccessCode, Auth, Campi, Home, Profile, Signature, Tcc, User)
│   ├── InputModel/              # SignSignatureInputModel
│   ├── Middlewares/             # GlobalExceptionHandler, LogMiddleware
│   ├── ResponseModels/          # LoginResponseModel, MessageSuccessResponseModel, PagedResultResponse, UserResponse
│   └── Validators/              # Validadores FluentValidation
│
└── gestaotcc.Test/
    ├── gestaotcc.Test.csproj
    └── UseCases/                # Suítes de testes unitários dos Casos de Uso
```

---

## 2. Mapeamento de Entidades, DTOs e Banco de Dados

### 2.1 Mapeamento Objeto-Relacional (PostgreSQL / Entity Framework Core)

O banco de dados relacional é o PostgreSQL 15, mapeado via EF Core (`AppDbContext`). A seguir constam as entidades e suas propriedades:

#### Tabela `Users` (`UserEntity`)
* **Chave Primária**: `Id` (bigint, autoincremento).
* **Propriedades**:
  * `Name` (varchar(100), NOT NULL)
  * `Email` (varchar(100), NOT NULL)
  * `Registration` (varchar(50), NULL) - Matrícula do aluno.
  * `CPF` (varchar(14), NOT NULL)
  * `SIAPE` (varchar(50), NULL) - Matrícula do servidor/professor.
  * `Password` (varchar(255), NOT NULL) - Hash Bcrypt.
  * `Status` (varchar(15), NOT NULL) - Enum: `ACTIVE`, `INACTIVE`, `WAITINGFORCONFIRMATION`.
  * `Phone` (varchar(15), NOT NULL)
  * `UserClass` (varchar(50), NULL) - Turma.
  * `Shift` (varchar(50), NULL) - Turno: `MORNING`, `AFTERNOON`, `NIGHT`, `DAYTIME`.
  * `Titration` (varchar(100), NULL) - Titulação acadêmica.
  * `CampiCourseId` (bigint, FK NULL) - Relacionamento com `CampiCourses`.
* **Relacionamentos**:
  * M:N com `ProfileEntity` via tabela de junção `user_profile`.
  * 1:N com `SignatureEntity` (`Signatures`).
  * 1:N com `DocumentEntity` (`Documents`).
  * 1:N com `UserTccEntity` (`UserTccs`).

#### Tabela `Profiles` (`ProfileEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `Role` (varchar(50), NOT NULL) - Enum: `ADMIN`, `COORDINATOR`, `SUPERVISOR`, `ADVISOR`, `STUDENT`, `BANKING`, `LIBRARY`.

#### Tabela `AccessCodes` (`AccessCodeEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `Code` (varchar(10), NOT NULL) - Código alfanumérico hash.
  * `Email` (varchar(100), NOT NULL)
  * `ExpirationDate` (timestamp, NOT NULL)
  * `IsUsed` (boolean, NOT NULL)

#### Tabela `Tccs` (`TccEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `Title` (varchar(255), NULL)
  * `Summary` (varchar(255), NULL)
  * `Status` (varchar(30), NOT NULL) - Enum: `IN_PROGRESS`, `COMPLETED`, `CANCELED`.
  * `Step` (varchar(40), NOT NULL) - Enum: `PROPOSAL_REGISTRATION` (1), `START_AND_ORGANIZATION` (2), `DEVELOPMENT_AND_MONITORING` (3), `PREPARATION_FOR_PRESENTATION` (4), `PRESENTATION_AND_EVALUATION` (5).
  * `CreationDate` (timestamp, NOT NULL)

#### Tabela `UserTccs` (`UserTccEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `UserId` (bigint, FK)
  * `TccId` (bigint, FK)
  * `ProfileId` (bigint, FK NULL) - Perfil desempenhado no TCC.
  * `BindingDate` (timestamp, NOT NULL)

#### Tabela `TccInvites` (`TccInviteEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `Email` (varchar(100), NOT NULL)
  * `Code` (varchar(10), NOT NULL)
  * `TccId` (bigint, FK)
  * `CampiCourseId` (bigint, FK NULL)

#### Tabela `TccCancellations` (`TccCancellationEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `Reason` (text, NOT NULL)
  * `CancellationDate` (timestamp, NOT NULL)
  * `IsApproved` (boolean, NOT NULL)
  * `TccId` (bigint, FK)
  * `StudentId` (bigint, FK)

#### Tabela `TccSchedules` (`TccScheduleEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `DefenseDate` (date, NOT NULL)
  * `DefenseTime` (time, NOT NULL)
  * `Location` (varchar(255), NOT NULL) - Sala física ou link de reunião online.
  * `TccId` (bigint, FK)

#### Tabela `DocumentTypes` (`DocumentTypeEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `Name` (varchar(255), NOT NULL)
  * `SignatureOrder` (int, NOT NULL)
  * `MethodSignature` (varchar(30), NOT NULL) - Enum: `ONLY_DOCS` ou `NOT_ONLY_DOCS`.

#### Tabela `Documents` (`DocumentEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `FileName` (varchar(255), NOT NULL)
  * `MinioFileName` (varchar(255), NOT NULL)
  * `TccId` (bigint, FK)
  * `DocumentTypeId` (bigint, FK)
  * `UserId` (bigint, FK NULL)

#### Tabela `Signatures` (`SignatureEntity`)
* **Chave Primária**: `Id` (bigint).
* **Propriedades**:
  * `SignatureDate` (timestamp, NOT NULL)
  * `DocumentId` (bigint, FK)
  * `UserId` (bigint, FK)
  * `ProfileId` (bigint, FK)

#### Tabelas de Estrutura Acadêmica: `Campi`, `Courses`, `CampiCourses`
* `CampiEntity` (`Campi`): `Id`, `Name`, `City`.
* `CourseEntity` (`Courses`): `Id`, `Name`, `Level`.
* `CampiCourseEntity` (`CampiCourses`): Tabela de junção contendo `Id`, `CampiId`, `CourseId`.

---

### 2.2 Enums do Domínio

| Enum | Valores | Descrição |
| :--- | :--- | :--- |
| `RoleType` | `ADMIN` (1), `COORDINATOR` (2), `SUPERVISOR` (3), `ADVISOR` (4), `STUDENT` (5), `BANKING` (6), `LIBRARY` (7) | Perfis de acesso e autorização |
| `StatusTccType` | `IN_PROGRESS` (1), `COMPLETED` (2), `CANCELED` (3) | Status do ciclo de vida do TCC |
| `StepTccType` | `PROPOSAL_REGISTRATION` (1), `START_AND_ORGANIZATION` (2), `DEVELOPMENT_AND_MONITORING` (3), `PREPARATION_FOR_PRESENTATION` (4), `PRESENTATION_AND_EVALUATION` (5) | Etapas do workflow de TCC |
| `MethoSignatureType` | `ONLY_DOCS` (1), `NOT_ONLY_DOCS` (2) | Modalidade de geração/assinatura de documentos |
| `UserStatusType` | `ACTIVE` (1), `INACTIVE` (2), `WAITINGFORCONFIRMATION` (3) | Estado da conta do usuário |
| `ShiftType` | `MORNING` (1), `AFTERNOON` (2), `NIGHT` (3), `DAYTIME` (4) | Turnos dos alunos/cursos |

---

### 2.3 Carga Inicial de Dados (Seed Data - `DbInitializer`)

A classe `DbInitializer` executa automaticamente no início da aplicação:
1. **Perfis Padrão**: Inserção dos 7 perfis (`ADMIN`, `COORDINATOR`, `SUPERVISOR`, `ADVISOR`, `BANKING`, `STUDENT`, `LIBRARY`).
2. **Câmpus e Cursos**: Popula 11 Câmpus e 22 Cursos técnicos/superiores com ressincronização automática de sequences.
3. **Usuário Administrador Inicial**: Cria o usuário `dev-test@ifpe.edu.br` com perfil `ADMIN` e senha padrão com hash Bcrypt.
4. **Tipos de Documento Padrão**: Cadastra os Anexos oficiais (ANEXO I a ANEXO VIII) e mapeia as permissões de assinatura por perfil em `documentType_profile`.

---

### 2.4 Mapeamento Completo de DTOs

Os DTOs estão organizados por contexto dentro de `gestaotcc.Domain.Dtos`:

* **AccessCode**: `ResendAccessCodeDTO`, `VerifyAccessCodeDTO`.
* **Auth**: `LoginDTO`, `NewPasswordDTO`, `TokenDTO`, `UpdatePasswordDTO`.
* **Campi**: `CourseDetailsForFindAllCampiDTO`, `FindAllCampiDTO`, `FindAllCourseByCampiCourseIdDTO`.
* **Email**: `SendEmailDTO`.
* **Home**: `GetInfoHomeDTO`.
* **InfosTcc**: `InfoAdvisorDTO`, `InfoBankingDTO`, `InfoStudentDTO`, `InfoTccDTO`.
* **Profile**: `FindAllProfilesDTO`.
* **Signature**: `AllDownloadDocumentsDTO`, `DownloadDocumentDTO`, `FindAllPendignSignatureUserDetailsDTO`, `FindAllPendingSignatureDTO`, `FindAllPendingSignatureDetailsDTO`, `FindDocumentDTO`, `SendPendingSignatureDTO`, `SendPendingSignatureDetailsDTO`, `SignSignatureDTO`, `StorageObjectDto`.
* **Tcc**: `CreateTccDTO`, `FindAllTccByFilterDTO`, `FindTccCancellationDTO`, `FindTccDTO`, `FindTccWorkflowDTO`, `FindTccWorkflowSignatureDTO`, `FindTccWorkflowSignatureDetailsNotOnlyDocsDTO`, `FindTccWorkflowSignatureDetailsNotOnlyDocsOtherSignaturesDTO`, `FindTccWorkflowSignatureDetailsOnlyDocsDTO`, `LinkBankingUserDTO`, `RequestCancellationTccDTO`, `ScheduleTccDTO`, `StudentsToCreateTccDTO`, `TccFilterDTO`, `UpdateTccDTO`, `VerifyCodeInviteTccDTO`.
* **User**: `AutoRegisterDTO`, `CreateUserDTO`, `FindAllUserByFilterDTO`, `FindAllUserDTO`, `FindUserByEmailDTO`, `FindUserByIdDTO`, `UpdateUserDTO`, `UserFilterDTO`.

---

## 3. Controllers REST, Endpoints e Casos de Uso (Use Cases)

A API disponibiliza 8 Controllers REST e 39 Casos de Uso (Use Cases) na camada de aplicação.

### 3.1 `AccessCodeController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/AccessCode/verify` | Anonymous | `VerifyAccessCodeDTO` | `VerifyAccessCodeUseCase` |
| `POST` | `/api/AccessCode/resend` | Anonymous | `ResendAccessCodeDTO` | `ResendAccessCodeUseCase` |

---

### 3.2 `AuthController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/Auth/login` | Anonymous | `LoginDTO` | `LoginUseCase` |
| `POST` | `/api/Auth/update-password` | Anonymous | `UpdatePasswordDTO` | `UpdatePasswordUseCase` |
| `POST` | `/api/Auth/new-password` | Anonymous | `NewPasswordDTO` | `NewPasswordUseCase` |

---

### 3.3 `CampiController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/Campi/all` | ADMIN, COORDINATOR, SUPERVISOR | N/A | `FindAllCampiUseCase` |
| `GET` | `/api/Campi/all/courses` | Autenticado | Claim (`campiCourseId`) | `FindAllCourseByCampiCourseIdUseCase` |

---

### 3.4 `HomeController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/Home` | Autenticado | Claim (`userId`) | `GetInfoHomeUseCase` |

---

### 3.5 `ProfileController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/Profile` | ADMIN, COORDINATOR, SUPERVISOR | N/A | `FindAllProfilesUseCase` |

---

### 3.6 `SignatureController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/Signature/pending` | Autenticado | Query (`userId?`), Claim (`campiCourseId`) | `FindAllPendingSignaturesUseCase` |
| `POST` | `/api/Signature` | Autenticado | `SignSignatureInputModel` (FormFile) | `SignSignatureUseCase` |
| `GET` | `/api/Signature/document/download` | Autenticado | Query (`tccId`, `documentId`) | `DownloadDocumentUseCase` |
| `GET` | `/api/Signature/document` | Autenticado | Query (`tccId`, `documentId`, `studentId`) | `FindDocumentUseCase` |
| `GET` | `/api/Signature/all/documents/download/{tccId}` | Autenticado | Route (`tccId`) | `AllDownloadDocumentsUseCase` |

---

### 3.7 `TccController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/Tcc` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | `CreateTccDTO` | `CreateTccUseCase` |
| `POST` | `/api/Tcc/code/verify` | Anonymous | `VerifyCodeInviteTccDTO` | `VerifyCodeInviteTccUseCase` |
| `GET` | `/api/Tcc/filter` | Autenticado | `TccFilterDTO`, Claim (`campiCourseId`) | `FindAllTccByFilterUseCase` |
| `GET` | `/api/Tcc` | Autenticado | Query (`tccId`) | `FindTccUseCase` |
| `GET` | `/api/Tcc/workflow` | Autenticado | Query (`tccId?`), Claim (`userId`) | `FindTccWorkflowUseCase` |
| `POST` | `/api/Tcc/banking` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | `LinkBankingUserDTO` | `LinkBankingUserUseCase` |
| `POST` | `/api/Tcc/cancellation/request` | STUDENT | `RequestCancellationTccDTO` | `RequestCancellationTccUseCase` |
| `POST` | `/api/Tcc/cancellation/approve` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | Query (`tccId`) | `ApproveCancellationTccUseCase` |
| `GET` | `/api/Tcc/cancellation` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | Query (`tccId`) | `FindTccCancellationUseCase` |
| `POST` | `/api/Tcc/schedule` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | `ScheduleTccDTO` | `CreateScheduleTccUseCase` |
| `PUT` | `/api/Tcc/schedule` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | `ScheduleTccDTO` | `EditScheduleTccUseCase` |
| `POST` | `/api/Tcc/schedule/email` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | Query (`tccId`) | `SendScheduleEmailUseCase` |
| `PUT` | `/api/Tcc/invite/code/{tccId}` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | Route (`tccId`), Body (`userEmail`) | `ResendInvitationCodeTccUseCase` |
| `PUT` | `/api/Tcc/{tccId}` | ADMIN, COORDINATOR, SUPERVISOR, ADVISOR | Route (`tccId`), `UpdateTccDTO` | `UpdateTccUseCase` |

---

### 3.8 `UserController` (`api/[controller]`)
| Método | Endpoint | Autorização | DTO / Entrada | Caso de Uso Invocado |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/User` | ADMIN, COORDINATOR, SUPERVISOR | `CreateUserDTO` | `CreateUserUseCase` |
| `GET` | `/api/User/email` | Autenticado | Query (`email`) | `FindUserByEmailUseCase` |
| `GET` | `/api/User/{userId}` | Autenticado | Route (`userId`) | `FindUserByIdUseCase` |
| `GET` | `/api/User/filter` | Autenticado | `UserFilterDTO`, Claim (`campiCourseId`) | `FindAllUserByFilterUseCase` |
| `POST` | `/api/User/autoregister` | Anonymous | `AutoRegisterDTO` | `AutoRegisterUseCase` |
| `PUT` | `/api/User` | ADMIN, COORDINATOR, SUPERVISOR | `UpdateUserDTO` | `UpdateUserUseCase` |
| `GET` | `/api/User/all` | ADMIN, COORDINATOR, SUPERVISOR | Query (`pageNumber`, `pageSize`) | `FindAllUserUseCase` |

---

### 3.9 Tarefas Recorrentes em Segundo Plano (Hangfire Jobs)

O agendador **Hangfire** está configurado em `HangfireExtension.cs` e executa 3 rotinas diárias às 05:00 (`0 5 * * *`):
1. `resend-invite-tcc`: Executa `ResendInvitationTccEmailUseCase` para reenviar convites de TCC pendentes.
2. `send-pending-signatures`: Executa `SendPendingSignatureUseCase` notificando por e-mail usuários com assinaturas pendentes.
3. `remove-filled-pdfs`: Executa `RemoveFilledPdfsUseCase` limpando arquivos temporários locais.

---

## 4. Bibliotecas e Serviços de Infraestrutura

### 4.1 Pacotes NuGet e Tecnologias

#### Framework
* **.NET 8.0 SDK** (`net8.0` / ASP.NET Core)

#### Persistência e Acesso a Dados
* **`Npgsql.EntityFrameworkCore.PostgreSQL`** (`v8.0.11`): Provider do EF Core para PostgreSQL.
* **`Microsoft.EntityFrameworkCore.Design` / `Tools`** (`v8.0.15`): Ferramentas CLI para Migrations.

#### Segurança e Autenticação
* **`Microsoft.AspNetCore.Authentication.JwtBearer`** (`v8.0.15`): Autenticação via tokens JWT.
* **`BCrypt.Net-Core`** (`v1.6.0`): Hashing seguro de senhas com salting.

#### Armazenamento de Arquivos (Object Storage)
* **`Minio`** (`v6.0.5`): SDK oficial do MinIO para armazenamento de documentos PDF.

#### Geração e Edição de Documentos (PDF)
* **`itext` & `itext.bouncy-castle-adapter`** (`v9.3.0`): Manipulação de PDFs e campos de formulário.
* **`PDFsharp`** (`v6.2.0`): Leitura e composição de PDFs.
* **`Scriban`** (`v6.2.1`): Motor de templates HTML para geração dinâmica de e-mails e termos.

#### Agendamento de Tarefas em Segundo Plano
* **`Hangfire.AspNetCore` / `Hangfire.PostgreSql`** (`v1.8.20` / `v1.20.12`): Dashboard e Jobs no PostgreSQL.

#### Validação de Dados
* **`FluentValidation` / `FluentValidation.AspNetCore`** (`v11.11.0` / `v11.3.0`): Validação declarativa de DTOs.

#### Observabilidade e Logs
* **`Serilog.AspNetCore`** (`v9.0.0`) & **`Serilog.Sinks.Grafana.Loki`** (`v8.3.0`): Logs estruturados enviados para o Grafana Loki.
* **`OpenTelemetry`** (`v1.12.0`): Coleta de Traces (Tempo / OTLP) e Métricas (`/metrics` Prometheus).

#### Documentação da API
* **`Swashbuckle.AspNetCore`** (`v6.4.0`): Interface Swagger UI com suporte a JWT Bearer.

---

### 4.2 Configuração dos Serviços em `Program.cs`

O arquivo `Program.cs` registra modularmente os serviços através de métodos de extensão:

```csharp
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddProblemDetails();
builder.Services.AddValidatorsFromAssemblyContaining<FindAllByFilterValidator>();

// Extensões de Infraestrutura
builder.Services.AddDbContextExtension(builder.Configuration);      // PostgreSQL / EF Core
builder.Services.AddCorsExtension(builder.Configuration);           // Políticas CORS
builder.Services.AddSwaggerExtension();                             // Swagger Gen + Bearer Auth
builder.Services.AddIocDependencies();                              // IoC Gateways e UseCases
builder.Services.AddAuthenticationExtension(builder.Configuration); // Autenticação JWT Bearer
builder.Host.AddSerilogExtension(builder.Configuration);            // Logger Serilog -> Loki + Console
builder.Services.AddHangfireExtension(builder.Configuration);       // Dashboard e Jobs Hangfire
builder.Services.AddOpenTelemetryExtension(builder.Environment, builder.Configuration); // OpenTelemetry
builder.Services.AddMinioExtension(builder.Configuration, builder.Environment);          // Cliente MinIO
```

---

## 5. Guia Prático de Manutenção, Migrations e Ambiente Local

### 5.1 Variáveis de Ambiente (`.env`)

As principais variáveis exigidas pelo backend estão no arquivo `.env`:

```env
# Banco de Dados
POSTGRES_USER=admin
POSTGRES_PASSWORD=password
POSTGRES_DB=gestao_db
PORT_MACHINE_POSTGRES=5432
DEFAULTCONNECTION="Host=postgres;Port=5432;Database=gestao_db;Username=admin;Password=password;"

# Backend API
TOKEN_KEY=GestaoTCCs2024SecretKeyForJWT123456
ACCESSTOKEN_EXPIRATION_TIME=8
COMBINATION_STRING_FOR_ACCESSCODE="combination"
PORT_MACHINE_BACKEND=8080
CORS_SETTINGS_URL_FRONT="https://gestao-tcc.local"

# E-mail (Mailpit)
MAILSETTINGS_HOST=mailpit
MAILSETTINGS_PORT=1025
MAILSETTINGS_NAME=Gestão Tcc
MAILSETTINGS_EMAILID=noreply@gestao-tcc.local

# MinIO Object Storage
MINIO_ENDPOINT="minio:9000"
MINIO_DOMAIN="http://localhost:9000"
MINIO_ACCESS_KEY="admin"
MINIO_SECRET_KEY="password"
MINIO_BUCKET_NAME="document-tccs-example"
```

---

### 5.2 Execução Local via Docker Compose
Na raiz do projeto:
```bash
docker compose -f docker-compose-development.yml up -d --build
```
Endereços disponíveis:
* **Backend API Swagger**: `http://localhost:8080/swagger`
* **PostgreSQL**: `localhost:5432` (Database: `gestao_db`)
* **Hangfire Dashboard**: `http://localhost:8080/hangfire`
* **Prometheus Metrics**: `http://localhost:8080/metrics`

---

### 5.3 Gerenciamento de Migrations com Entity Framework Core

#### Criar uma nova migration:
```bash
dotnet ef migrations add <NomeDaMigration> \
  --project backend/gestaotcc.Infra/gestaotcc.Infra.csproj \
  --startup-project backend/gestaotcc.WebApi/gestaotcc.WebApi.csproj \
  --output-dir Database/PostgresSql/Migrations
```

#### Aplicar migrations pendentes:
```bash
dotnet ef database update \
  --project backend/gestaotcc.Infra/gestaotcc.Infra.csproj \
  --startup-project backend/gestaotcc.WebApi/gestaotcc.WebApi.csproj
```

#### Remover a última migration não aplicada:
```bash
dotnet ef migrations remove \
  --project backend/gestaotcc.Infra/gestaotcc.Infra.csproj \
  --startup-project backend/gestaotcc.WebApi/gestaotcc.WebApi.csproj
```

---

### 5.4 Execução da Suíte de Testes Unitários

```bash
dotnet test backend/gestaotcc.Test/gestaotcc.Test.csproj
```