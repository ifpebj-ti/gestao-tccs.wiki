# 📋 User Stories – Plataforma de Gestão de TCC

## 1. **Login e Verificação de Cadastro**

- **US01**: Como um **usuário**, eu quero fazer login com meu e-mail e senha para acessar o sistema.  
  **Detalhamento:**  
  - Deve haver uma tela de login com campos para e-mail e senha.  
  - O sistema deve validar as credenciais informadas.  
  - Após o login, redirecionar o usuário para sua dashboard com base no perfil.

- **US02**: Como um **usuário não cadastrado**, eu quero receber uma mensagem explicando que devo contatar meu coordenador ou supervisor para obter acesso, para que eu saiba como proceder.  
  **Detalhamento:**  
  - Se o login falhar e o e-mail não estiver cadastrado, exibir uma mensagem clara com instruções.  
  - A mensagem deve orientar a entrar em contato com o coordenador/supervisor responsável.


## 2. **Primeiro Acesso do Aluno**

- **US03**: Como um **aluno**, eu quero receber um código de acesso por e-mail ao ser vinculado a um TCC, para iniciar meu cadastro.  
  **Detalhamento:**  
  - O código de acesso é gerado automaticamente ao vincular aluno ao TCC.  
  - O sistema envia o código para o e-mail do aluno.

- **US04**: Como um **aluno**, eu quero validar meu código de primeiro acesso para confirmar meu vínculo com o TCC.  
  **Detalhamento:**  
  - Criar tela para o aluno informar o código recebido.  
  - Verificar validade e vinculação correta do código com o aluno.

- **US05**: Como um **aluno**, eu quero preencher meus dados pessoais após validar o código, para completar meu perfil.  
  **Detalhamento:**  
  - Após validar o código, redirecionar para um formulário com dados como nome, telefone, curso, matrícula etc.  
  - Os dados devem ser salvos no banco ao final.

- **US06**: Como um **aluno**, eu quero definir uma senha após preencher meus dados, para poder acessar o sistema normalmente.  
  **Detalhamento:**  
  - Após preencher os dados, o sistema deve solicitar uma senha de acesso.  
  - A senha será utilizada no login padrão posteriormente.


## 3. **Dashboard e Visualização de Pendências**

- **US07**: Como um **usuário (aluno/orientador/banca)**, eu quero ver apenas as minhas pendências de assinatura ao fazer login, para saber o que preciso assinar.  
  **Detalhamento:**  
  - Mostrar lista de documentos pendentes para o usuário logado.  
  - Cada item deve conter nome do TCC, tipo de documento, prazo e botão para assinar.

- **US08**: Como um **coordenador ou supervisor**, eu quero visualizar todas as pendências do sistema, inclusive as minhas, para ter uma visão geral das assinaturas pendentes.  
  **Detalhamento:**  
  - Tela de pendências globais com filtro por usuário, curso e tipo de documento.  
  - Possibilidade de exportar relatório das pendências.


## 4. **Assinatura de Documentos**

- **US09**: Como um **usuário**, eu quero assinar documentos relacionados ao TCC no qual estou envolvido, para colaborar com o processo de formalização.  
  **Detalhamento:**  
  - Cada documento deve possuir botão de assinatura digital.  
  - A assinatura deve ser registrada com data e IP.

- **US10**: Como um **usuário**, eu quero receber notificações de documentos pendentes de assinatura, para não esquecer de assinar.  
  **Detalhamento:**  
  - Sistema envia e-mail e notificação interna quando houver documento pendente.  
  - Notificações devem ser recorrentes até a assinatura.

- **US11**: Como um **usuário**, eu quero seguir um fluxo estruturado de assinatura, para garantir que todos assinem os documentos corretamente.  
  **Detalhamento:**  
  - Definir ordem de assinaturas (ex: orientador → aluno → banca → coordenação).  
  - Documentos só avançam para o próximo assinante após a etapa anterior ser concluída.


## 5. **Cadastro de Proposta de TCC (Orientador)**

- **US12**: Como um **orientador**, eu quero cadastrar uma proposta de TCC com um ou mais alunos vinculados, para iniciar o projeto de TCC.  
  **Detalhamento:**  
  - Tela para preenchimento de título, resumo, curso, alunos envolvidos.  
  - Campos obrigatórios com validação e confirmação final.

- **US13**: Como um **orientador**, eu quero que o sistema envie o código de primeiro acesso ao aluno vinculado, para que ele possa concluir seu cadastro.  
  **Detalhamento:**  
  - Após submeter a proposta, o sistema envia automaticamente e-mails para os alunos vinculados com o código e instruções.


## 6. **Gerenciamento do TCC**

- **US14**: Como um **aluno**, eu quero visualizar o status das assinaturas dos documentos do meu TCC, para acompanhar o progresso.  
  **Detalhamento:**  
  - Tela com lista dos documentos e status: pendente, assinado, aguardando.  
  - Deve informar quem já assinou e quem falta.

- **US15**: Como um **orientador**, eu quero adicionar docentes à banca do TCC, para compor o grupo avaliador da defesa.  
  **Detalhamento:**  
  - Lista de docentes disponíveis para seleção.
  - Seguir regras para preenchimento da banca: constituída por 3 (três) membros, entre eles o/a orientador/a e 1 (um) membro convidado externo ao curso.

- **US16**: Como um **orientador**, eu quero que os membros da banca recebam notificações, para que saibam que foram atribuídos ao TCC.  
  **Detalhamento:**  
  - Envio automático de e-mail com informações do TCC e convite para avaliação.  
  - Notificação também na plataforma.

- **US17**: Como um **orientador**, eu quero agendar a defesa do TCC e enviar convite via Google Agenda, para organizar a participação.  
  **Detalhamento:**  
  - Tela para definir data, hora, local (ou link do Meet).  
  - Integração com a API do Google Calendar para envio do convite.

- **US18**: Como um **orientador**, eu quero enviar o resumo do trabalho aos participantes da defesa, para que eles possam se preparar.  
  **Detalhamento:**  
  - Campo para anexar ou digitar o resumo.  
  - Envio automático do conteúdo junto com o convite da defesa.

- **US19**: Como um **orientador**, eu quero solicitar o cancelamento de um TCC, para que o coordenador ou supervisor analise e aprove a decisão.  
  **Detalhamento:**  
  - Tela com justificativa obrigatória e botão para solicitar cancelamento.  
  - Histórico da solicitação visível para o coordenador.

- **US20**: Como um **coordenador ou supervisor**, eu quero efetivar o cancelamento de um TCC solicitado pelo orientador, para encerrar oficialmente o projeto.  
  **Detalhamento:**  
  - Tela com lista de solicitações pendentes.  
  - Opção de aprovar ou rejeitar, com espaço para justificativa.


## 7. **Gestão de Usuários**

- **US21**: Como um **coordenador ou supervisor**, eu quero adicionar novos usuários (orientadores, supervisores, coordenadores), para expandir o acesso ao sistema.  
  **Detalhamento:**  
  - Formulário para cadastrar nome, e-mail, perfil e curso.  
  - Envio de e-mail com link de acesso inicial e definição de senha.


## 8. **Regras da Banca**

- **US22**: Como um **membro da banca**, eu quero assinar documentos do TCC no qual fui atribuído, para cumprir meu papel avaliador.  
  **Detalhamento:**  
  - Tela de documentos atribuídos ao membro da banca.  
  - Sistema habilita assinatura após conclusão da defesa.

- **US23**: Como um **membro da banca**, eu quero avaliar a defesa do TCC, para contribuir com o julgamento do trabalho apresentado.  
  **Detalhamento:**  
  - Formulário de avaliação com critérios definidos pela instituição.  
  - Envio da avaliação junto com a assinatura final.

## 9. **Acompanhamento Geral de TCCs**

- **US24**: Como um usuário da secretaria, eu quero visualizar todos os TCCs em andamento, para acompanhar o progresso dos alunos e o andamento geral do processo.

  **Detalhamento:** 

  - Tela com a lista de todos os TCCs ativos.
  - Para cada TCC, deve ser possível visualizar: título, orientador, alunos envolvidos, porcentagem de conclusão (ex: com base nas assinaturas já finalizadas e entrega de pré-projeto do TCC).
  - Disparo de e-mails aos envolvidos (alunos, orientador, membros da banca) com lembretes sobre pendências do TCC, como assinaturas e agendamentos.