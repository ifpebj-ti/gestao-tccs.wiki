# Gradus Flow — Documentação do Frontend

## Visão geral

O frontend do **Gradus Flow** é uma aplicação Web desenvolvida para servir como interface principal de interação entre estudantes, orientadores, coordenadores, supervisores, membros de banca examinadora e equipe da biblioteca no gerenciamento de Trabalhos de Conclusão de Curso (TCCs).

A aplicação é responsável por:
* Prover autenticação e controle de acesso baseado em papéis (RBAC).
* Apresentar dashboards com indicadores e status de TCCs.
* Permitir o cadastro de propostas de TCC, novos usuários e agendamentos de defesa.
* Oferecer interfaces para acompanhamento do fluxo de etapas do TCC e assinatura digital de anexos.
* Disponibilizar visualização e download de documentos gerados e compactados.

---

## Tecnologias utilizadas

A tabela a seguir apresenta a relação de tecnologias, bibliotecas e utilitários efetivamente encontrados no código do frontend:

| Tecnologia | Utilização |
|---|---|
| **Next.js 15** (`v15.5.6`) | Framework React com suporte a App Router, SSR, Server Components e middleware de roteamento. |
| **React 19** (`v19.0.0`) | Biblioteca para construção da interface de usuário baseada em componentes reativos. |
| **TypeScript 5** (`v5.x`) | Superset JavaScript que adiciona tipagem estática ao projeto. |
| **Turbopack** | Ferramenta de empacotamento em modo de desenvolvimento (`next dev --turbopack`). |
| **Tailwind CSS v4** (`v4.1.6`) | Framework de estilização utilitário processado via `@tailwindcss/postcss`. |
| **Radix UI** | Primitivas de UI acessíveis para diálogos, dropdowns, abas e checkboxes (`@radix-ui/react-*`). |
| **Shadcn UI** | Componentes de interface modulares localizados em `src/components/ui/`. |
| **React Hook Form** (`v7.56.4`) | Gerenciamento de estado de formulários e performance de renderização. |
| **Zod** (`v3.24.4`) | Validação declarativa de esquemas de dados integrada ao React Hook Form via `@hookform/resolvers`. |
| **js-cookie** (`v3.0.5`) | Leitura, gravação e remoção de cookies HTTP no navegador (`token` e `access_token_temp`). |
| **jwt-decode** (`v4.0.0`) | Decodificação no cliente dos payloads dos tokens JWT para extração de claims de usuário e papéis. |
| **react-toastify** (`v11.0.5`) | Exibição de notificações do sistema (mensagens de sucesso, alertas e erros de API). |
| **next-runtime-env** (`v3.3.0`) | Injeção dinâmica de variáveis de ambiente em tempo de execução (`NEXT_PUBLIC_API_URL`). |
| **Lucide React** & **FontAwesome** | Conjuntos de ícones vetoriais utilizados na interface e campos de formulário. |

---

## Estrutura do projeto

A estrutura do diretório `frontend/src` está organizada da seguinte forma:

```text
src/
├── middleware.ts               # Middleware global de autenticação e proteção de rotas (RBAC)
├── constants/
│   └── constants.ts            # Mapeamentos estáticos de perfis, status e turnos
├── lib/
│   └── utils.ts                # Função utilitária cn() para fusão de classes Tailwind
├── components/
│   ├── AlertModal/             # Modal genérico para alertas e confirmações
│   ├── CardHome/               # Cards de resumo estatístico da página inicial
│   ├── CollapseCard/           # Card expansível para exibição de listas
│   ├── CustomFileInput/        # Componente para seleção e upload de arquivos PDF
│   ├── Header/                 # Cabeçalho com identificação do usuário e alertas de segurança
│   ├── Steps/                  # Indicador visual das 6 etapas do workflow de TCC
│   ├── TccTabs/                # Abas internas de navegação ("Assinaturas" / "Informações")
│   ├── UserProfile/            # Menu dropdown com perfil e papéis do usuário logado
│   ├── VersionDisplay/         # Badge fixo com a versão corrente da aplicação
│   ├── tcc-details/            # Painéis específicos da tela de detalhes do TCC
│   │   ├── ActionPanel.tsx
│   │   ├── AdvisorInfoSection.tsx
│   │   ├── BankingInfoSection.tsx
│   │   ├── CancellationModal.tsx
│   │   ├── StudentInfoSection.tsx
│   │   ├── TccHeader.tsx
│   │   └── TccInfoSection.tsx
│   └── ui/                     # Componentes primitivos Shadcn UI / Radix UI
└── app/
    ├── globals.css             # Estilos globais e importações do Tailwind CSS
    ├── layout.tsx              # Layout raiz da aplicação
    ├── not-found.tsx           # Tela customizada de Erro 404
    ├── page.tsx                # Rota / (Tela de Login)
    ├── firstAccess/            # Rota /firstAccess (Verificação de e-mail e código de primeiro acesso)
    ├── newPassword/            # Rota /newPassword (Cadastro de primeira senha)
    ├── autoRegister/           # Rota /autoRegister (Autocadastro de estudante)
    ├── forgotPassword/         # Rota /forgotPassword (Solicitação de recuperação de senha)
    ├── updatePassword/         # Rota /updatePassword (Alteração de senha)
    ├── unauthorized/           # Rota /unauthorized (Página de Acesso Negado 403)
    ├── (auth)/                 # Grupo de rotas autenticadas sob layout compartilhado
    │   ├── layout.tsx          # Layout autenticado contendo o Header
    │   ├── homePage/           # Dashboard com resumo e TCCs do usuário
    │   ├── newTCC/             # Formulário de abertura de proposta de TCC
    │   ├── newUser/            # Cadastro de novos usuários
    │   ├── users/              # Listagem e edição de usuários (/users, /users/details)
    │   ├── ongoingTCCs/        # TCCs em andamento (/ongoingTCCs, /details, /signatures)
    │   ├── completedTCCs/      # TCCs concluídos (/completedTCCs, /[id])
    │   ├── myTCC/              # Painel exclusivo do estudante (/myTCC/details, /myTCC/signatures)
    │   └── pendingSignatures/  # Central de assinaturas pendentes (/pendingSignatures, /signature/[documentId])
    ├── hooks/                  # Custom hooks de integração com a API REST
    └── schemas/                # Schemas de validação Zod para os formulários
```

---

## Rotas e páginas

A tabela a seguir descreve todas as rotas configuradas na aplicação frontend:

| Rota | Página / finalidade |
| --- | --- |
| `/` | Tela inicial de login com autenticação por e-mail e senha. |
| `/firstAccess` | Validação de e-mail e código de acesso para primeiro acesso do estudante. |
| `/newPassword` | Cadastro da senha definitiva do estudante após validação do código. |
| `/autoRegister` | Formulário de autocadastro do estudante vinculado ao código de acesso. |
| `/forgotPassword` | Solicitação de envio de código para recuperação de senha. |
| `/updatePassword` | Formulário para alteração de senha de usuário autenticado ou temporário. |
| `/unauthorized` | Exibição de mensagem de erro de permissão (HTTP 403). |
| `/homePage` | Dashboard com cards de resumo estatístico e atalhos rápidos do sistema. |
| `/newUser` | Formulário para cadastro manual de usuários por perfis administrativos. |
| `/users` | Tabela com listagem paginada e busca de usuários por filtro. |
| `/users/details` | Visualização detalhada e formulário de edição de usuário. |
| `/newTCC` | Cadastro de nova proposta de TCC e envio de convites por e-mail. |
| `/ongoingTCCs` | Listagem e filtro de TCCs com status em andamento. |
| `/ongoingTCCs/details` | Visualização detalhada de um TCC em andamento e agendamento de defesa. |
| `/ongoingTCCs/signatures` | Acompanhamento do progresso das assinaturas dos anexos do TCC. |
| `/completedTCCs` | Listagem do acervo de TCCs com status concluído. |
| `/completedTCCs/[id]` | Visualização de informações e download de documentos de um TCC concluído. |
| `/myTCC/details` | Painel de visualização dos dados do próprio TCC do aluno logado. |
| `/myTCC/signatures` | Painel do aluno para acompanhamento das assinaturas do seu TCC. |
| `/pendingSignatures` | Central de pendências de assinatura de documentos do usuário. |
| `/pendingSignatures/signature/[documentId]` | Interface para assinatura digital ou upload de documento assinado. |

---

## Componentes

Os componentes reutilizáveis do frontend estão organizados de acordo com sua função:

### Componentes de Estrutura e Navegação
* **`Header`** (`src/components/Header/index.tsx`): Barra superior contendo a marca do IFPE e do Gradus Flow, botão para troca de senha de contas de teste ou com senha padrão, alertas de segurança e o acionador do perfil.
* **`UserProfile`** (`src/components/UserProfile/index.tsx`): Menu suspenso (DropdownMenu) que exibe o nome do usuário logado, os perfis/papéis ativos atribuídos ao seu cadastro e o botão para encerrar a sessão (logout).
* **`TccTabs`** (`src/components/TccTabs/index.tsx`): Abas de alternância entre a visão de "Assinaturas" e "Informações" no contexto de um TCC específico.
* **`Steps`** (`src/components/Steps/index.tsx`): Linha do tempo responsiva com círculos numerados e indicadores visuais representando as 6 etapas do TCC (`1. Cadastro de Proposta`, `2. Início e Organização`, `3. Desenvolvimento e Acompanhamento`, `4. Preparação para Apresentação`, `5. Apresentação e Avaliação`, `6. Finalização e Publicação`).

### Componentes de Dados e Exibição
* **`CardHome`** (`src/components/CardHome/index.tsx`): Card de exibição estatística utilizado na tela inicial para exibir contadores de TCCs.
* **`CollapseCard`** (`src/components/CollapseCard/index.tsx`): Componente expansível utilizado para apresentar resumos de TCCs e listas de documentos de forma compacta.
* **`VersionDisplay`** (`src/components/VersionDisplay/index.tsx`): Elemento discreto fixado no canto inferior direito informando a versão da aplicação (`NEXT_PUBLIC_APP_VERSION` ou `'dev'`).

### Componentes da Tela de Detalhes do TCC (`src/components/tcc-details/`)
* **`TccHeader.tsx`**: Apresenta o título, resumo, curso e os badges de status e etapa do TCC.
* **`TccInfoSection.tsx`**: Exibe datas de criação, atualização e informações acadêmicas gerais.
* **`StudentInfoSection.tsx`**: Apresenta a lista de estudantes vinculados ao TCC com foto, nome e e-mail.
* **`AdvisorInfoSection.tsx`**: Exibe dados do professor orientador e coorientador.
* **`BankingInfoSection.tsx`**: Apresenta os membros da banca examinadora e os botões para vincular ou editar membros.
* **`ActionPanel.tsx`**: Centraliza os botões de ação dinâmica (agendamento de defesa, envio de e-mails, solicitação ou aprovação de cancelamento).
* **`CancellationModal.tsx`**: Modal de formulário para preenchimento da justificativa de solicitação de cancelamento pelo estudante.

---

## Layout e navegação

O gerenciamento de layout no Next.js App Router é estruturado em dois níveis principais:

1. **Layout Raiz (`src/app/layout.tsx`)**:
   * Define o HTML base, importa os estilos globais (`globals.css`), configura as fontes Geist e inicializa o container de notificações `ToastContainer` do `react-toastify` e o componente `VersionDisplay`.

2. **Layout Autenticado (`src/app/(auth)/layout.tsx`)**:
   * Envolve todas as páginas pertencentes ao grupo `(auth)`.
   * Renderiza o componente `Header` no topo e define o container principal `<main>` com espaçamento e padding responsivo para o conteúdo interno.

A proteção de rotas no cliente é feita pelo middleware (`src/middleware.ts`). Quando o usuário tenta acessar qualquer subrota de `(auth)`, o middleware intercepta o cookie `token`. Se o cookie não existir, o usuário é redirecionado para a página de login (`/`). Se existir, o token é decodificado e seus papéis são validados em relação às permissões exigidas pela rota.

---

## Perfis e áreas do sistema

O controle de acesso no frontend ajusta a interface conforme o perfil informado no token JWT:

| Perfil (`RoleType`) | Acesso e Visibilidade no Frontend |
| --- | --- |
| `ADMIN` | Acesso total a todas as rotas protegidas (`/homePage`, `/newUser`, `/users`, `/newTCC`, `/ongoingTCCs`, `/completedTCCs`, `/pendingSignatures`). |
| `COORDINATOR` | Acesso a gestão de usuários (`/newUser`, `/users`), abertura de TCCs (`/newTCC`), acompanhamento (`/ongoingTCCs`, `/completedTCCs`) e assinaturas. |
| `SUPERVISOR` | Permissões equivalentes à coordenação para supervisão do fluxo de TCCs do câmpus. |
| `ADVISOR` | Acesso a abertura de TCCs (`/newTCC`), acompanhamento de orientandos (`/ongoingTCCs`), acervo concluído (`/completedTCCs`) e assinaturas pendentes. |
| `STUDENT` | Acesso restrito ao painel do seu próprio TCC (`/myTCC/details`, `/myTCC/signatures`), central de assinaturas (`/pendingSignatures`) e solicitação de cancelamento. Alunos possuem permissão excepcional para visualizar detalhes de um TCC concluído específico caso acessem o link diretamente. |
| `BANKING` | Acesso a TCCs em andamento dos quais faz parte da banca (`/ongoingTCCs`) e central de assinaturas de fichas avaliativas (`/pendingSignatures`). |
| `LIBRARY` | Acesso a consulta de TCCs em andamento (`/ongoingTCCs`), acervo de concluídos (`/completedTCCs`) e recepção do termo de entrega. |

---

## Formulários e interações

Os formulários do frontend são construídos utilizando **React Hook Form** e validados por esquemas **Zod** (`src/app/schemas/`):

* **Formulário de Login (`useLogin.ts` / `loginSchema.ts`)**: Valida e-mail e senha, realiza requisição `POST /Auth/login` e armazena o cookie `token`.
* **Formulário de Abertura de TCC (`useNewTcc.ts` / `newTccSchema.ts`)**: Coleta dados da proposta, título, resumo, aluno(s) e envia requisição `POST /Tcc`.
* **Formulário de Cadastro de Usuário (`useNewUser.ts` / `newUserSchema.ts`)**: Coleta nome, e-mail, CPF, matrícula, perfil, turno e curso para criação de novos usuários via `POST /User`.
* **Formulário de Edição de Usuário (`useEditUser.ts` / `editUserSchema.ts`)**: Atualiza dados cadastrais e status via `PUT /User`.
* **Formulário de Assinatura de Documento (`useSignaturePage.ts`)**: Permite a seleção de arquivo PDF assinado via `CustomFileInput`, realizando o envio em formato `multipart/form-data` para `POST /Signature`.
* **Modais de Confirmação**: O componente `AlertModal` e `CancellationModal` gerenciam confirmações antes de disparar requisições de cancelamento ou alteração de estado.

---

## Estilização e identidade visual

* **Tailwind CSS v4**: Utiliza a nova arquitetura do Tailwind v4 declarada em `src/app/globals.css` através da diretiva `@import "tailwindcss";`.
* **Cores Institucionais**: A cor primária padrão da aplicação é a tonalidade azul `#1351B4`, aplicada em botões, links, bordas de abas ativas e componentes da linha do tempo.
* **Componentes Shadcn/Radix UI**: Os estilos visuais dos componentes primitivos (`Input`, `Button`, `Dialog`, `DropdownMenu`) estão localizados em `src/components/ui/` e utilizam a função `cn()` para fusão segura de classes.

---

## Fluxo de navegação

O diagrama abaixo ilustra o fluxo principal de navegação do usuário a partir da autenticação:

```mermaid
flowchart TD
    Login["Página de Login ( / )"] -->|Autenticado| HomePage["Dashboard ( /homePage )"]
    Login -->|Primeiro Acesso| FirstAccess["Verificação ( /firstAccess )"]
    FirstAccess --> NewPassword["Nova Senha ( /newPassword )"]
    NewPassword --> AutoRegister["Autocadastro ( /autoRegister )"]
    
    HomePage -->|Servidor / Professor| NewTCC["Nova Proposta ( /newTCC )"]
    HomePage -->|Servidor / Professor| Users["Gestão de Usuários ( /users )"]
    HomePage -->|Todos| OngoingTCCs["TCCs em Andamento ( /ongoingTCCs )"]
    HomePage -->|Estudante| MyTCC["Meu TCC ( /myTCC/details )"]
    HomePage -->|Com pendência| PendingSignatures["Central de Assinaturas ( /pendingSignatures )"]
    
    OngoingTCCs --> Details["Detalhes do TCC ( /ongoingTCCs/details )"]
    OngoingTCCs --> Signatures["Assinaturas do TCC ( /ongoingTCCs/signatures )"]
    PendingSignatures --> SignDoc["Assinar Documento ( /pendingSignatures/signature/[id] )"]
```

---

## Guia rápido de manutenção

A tabela a seguir indica os arquivos e diretórios principais para realizar manutenções no frontend:

| Necessidade | Local principal |
| --- | --- |
| Criar ou alterar uma página/rota | `src/app/` ou `src/app/(auth)/` |
| Modificar regras de proteção de rotas ou permissões | `src/middleware.ts` |
| Adicionar ou alterar componentes genéricos de UI | `src/components/ui/` |
| Modificar cabeçalho ou perfil do usuário | `src/components/Header/index.tsx` ou `src/components/UserProfile/index.tsx` |
| Alterar validação de um formulário | `src/app/schemas/` |
| Alterar integração com endpoint REST ou lógica de formulário | `src/app/hooks/` |
| Alterar cores ou estilos globais | `src/app/globals.css` ou `src/lib/utils.ts` |
| Alterar constantes de opções (Perfis, Status, Turnos) | `src/constants/constants.ts` |

---

## Considerações finais

O frontend do **Gradus Flow** apresenta uma arquitetura limpa e moderna baseada em Next.js App Router, garantindo a separação entre componentes de apresentação, hooks de controle e schemas de validação.

Pontos de atenção para manutenções futuras:
* Sempre manter os esquemas Zod (`src/app/schemas/`) sincronizados com as restrições e DTOs da API backend.
* Ao adicionar rotas que exijam restrição de papéis, atualizar o mapa `protectedRoutes` em `src/middleware.ts`.
* Garantir o uso da variável `NEXT_PUBLIC_API_URL` injetada via `next-runtime-env` em novos hooks que realizarem requisições HTTP.