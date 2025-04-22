## **1. Introdução**
Este documento apresenta o Modelo Entidade-Relacionamento (ER) para o sistema de Gestão de TCCs. O objetivo é descrever as entidades, seus atributos e os relacionamentos, servindo de base para a implementação do banco de dados relacional que sustentará o sistema.

## **2. Escopo**
O sistema de Gestão de TCCs permite o acompanhamento do processo de Trabalho de Conclusão de Curso, desde a submissão da proposta até a avaliação final, contemplando funcionalidades como login, fluxo de assinaturas digitais, gerenciamento de bancas, agendamento de defesas e notificações por e-mail.

## **3. Minimundo**
O sistema de Gestão de TCCs visa informatizar e facilitar o acompanhamento de Trabalhos de Conclusão de Curso em instituições de ensino superior. Os principais usuários do sistema são alunos, orientadores, membros da banca avaliadora, coordenadores de curso, supervisores de TCC e a equipe da secretaria, sendo esses também o.

Cada usuário possui, **pelo menos**, um perfil de acesso definido, como aluno, orientador, coordenador, supervisor, avaliador da banca ou responsável pela secretaria. O acesso ao sistema é realizado via login com e-mail e senha, e o primeiro acesso dos alunos é liberado por meio de um código único enviado por e-mail.

O processo se inicia com o cadastro do TCC, feito por um orientador, que vincula um ou mais alunos à proposta. A proposta inclui título, resumo e status, podendo ser atualizada durante o desenvolvimento do trabalho. Todos os documentos relacionados ao TCC, como termos de compromisso, atas e fichas de avaliação, são gerados digitalmente e armazenados no sistema. Esses documentos seguem um fluxo de assinatura eletrônica conforme ordem definida, sendo registrados dados como o assinante e horário da assinatura.

Cada TCC deve contar com uma banca avaliadora, composta por professores internos e externos, definidos pelo orientador e aprovados pela coordenação. A banca é registrada no sistema com informações sobre os membros e seus papéis. Após a formação da banca, é possível agendar uma defesa, informando data, horário, local e link (quando online).

Após a defesa, os membros da banca submetem individualmente suas avaliações, com notas e comentários, as quais ficam registradas no sistema. Ao final, a nota final é consolidada e disponibilizada para os envolvidos.

Durante todo o processo, os usuários recebem notificações automáticas por e-mail ou dentro da plataforma, informando sobre prazos, agendamentos, pendências de assinatura, entre outros eventos. Também é possível realizar uma solicitação de cancelamento do TCC, registrada e acompanhada pelo sistema com justificativa e aprovação da coordenação.

O sistema visa garantir a transparência, rastreabilidade e eficiência no gerenciamento de TCCs, promovendo um processo mais organizado, acessível e seguro para todos os envolvidos.

## **4. Diagrama Entidade-Relacionamento (ER)**
Ao ser finalizado, a imagem do diagrama de Entidade-Relacionamento do projeto de Gestão de TCCs será adicionada aqui nessa seção.

## **5. Descrição das Entidades e Atributos**
### **5.1 Usuário**
* **Descrição:** Representa os usuários do sistema, como alunos, orientadores, membros da banca, coordenadores, supervisores e equipe da secretaria.
* **Atributos:**
  * ID (PK): Identificador único do usuário.
  * nome: Nome completo do usuário.
  * email: Endereço de e-mail.
  * senha: Senha criptografada.
  * perfil: Tipo de usuário (aluno, orientador, coordenador, etc.).
  * curso: Curso ao qual está vinculado (quando aplicável).
  * status: Ativo, Inativo, Aguardando Confirmação.

### **5.2 TCC**
* **Descrição:** Representa o trabalho de conclusão de curso criado pelo orientador e vinculado aos alunos.
* **Atributos:**
  * ID (PK): Identificador único do TCC.
  * titulo: Título do trabalho.
  * resumo: Resumo da proposta.
  * status: Situação atual (em andamento, cancelado, concluído, etc.).
  * data_criacao: Data de criação da proposta.

### **5.3 Documento**
* **Descrição:** Representa documentos oficiais que precisam ser assinados pelos envolvidos.
* **Atributos:**
  * ID (PK): Identificador único do Documento.
  * id_tcc (FK): Referência ao TCC.
  * tipo: Tipo de documento (termo de compromisso, ficha de avaliação, etc.).
  * caminho_arquivo: URL ou diretório do documento no servidor.
  * status: pendente, assinado.
  * ordem_assinatura: ordem definida no fluxo (ex: 1=orientador, 2=aluno...).

### **5.4 Assinatura**
* **Descrição:** Registro de uma assinatura de um usuário em um documento.
* **Atributos:**
  * ID (PK): Identificador único da Assinatura.
  * id_documento (FK): Referência ao documento.
  * id_usuario (FK): Referência ao usuário que assinou.
  * data_assinatura: Data e hora da assinatura.
  * ip_assinatura: IP da máquina usada para assinar.

### **5.5 Banca**
* **Descrição:** Representa a composição da banca avaliadora de um TCC.
* **Atributos:**
  * ID (PK): Identificador único da Banca.
  * id_tcc (FK): Referência ao TCC.
  * status: composta, aguardando confirmação, avaliada.

### **5.6 Avaliação**
* **Descrição:** Representa a avaliação enviada por um membro da banca após a defesa.
* **Atributos:**
  * ID (PK): Identificador único da Avaliação.
  * id_membro_banca (FK): Membro que realizou a avaliação.
  * id_tcc (FK): Referência ao TCC.
  * nota: Nota atribuída.
  * observacoes: Comentários adicionais.
  * data_envio: Data da submissão.

### **5.7 Defesa**
* **Descrição:** Representa o agendamento da defesa do TCC.
* **Atributos:**
  * ID (PK): Identificador único da Defesa.
  * id_tcc (FK): Referência ao TCC.
  * data_hora: Data e hora da defesa.
  * nota: Nota atribuída.
  * local: Local físico ou link da videoconferência.
  * resumo: Resumo enviado para os participantes.

### **5.8 Notificacao**
* **Descrição:** Representa notificações enviadas aos usuários (internas ou por e-mail).
* **Atributos:**
  * ID (PK): Identificador único da Notificação.
  * id_usuario (FK): Destinatário da notificação.
  * titulo: Assunto da notificação.
  * conteudo: Texto da notificação.
  * tipo: email ou interna.
  * enviada_em: Data/hora de envio.

### **5.9 CodigoAcesso**
* **Descrição:** Representa o código enviado ao aluno para primeiro acesso.
* **Atributos:**
  * ID (PK): Identificador único do Código de Acesso.
  * id_usuario (FK): Referência ao aluno.
  * codigo: Código enviado por e-mail.
  * expiracao: Data e hora de expiração do código.
  * utilizado: Booleano indicando se já foi utilizado.

### **5.10 CancelamentoTCC**
* **Descrição:** Representa uma solicitação de cancelamento de TCC.
* **Atributos:**
  * ID (PK): Identificador único do Cancelamento de TCC.
  * id_tcc (FK): Referência ao TCC.
  * id_orientador (FK): Usuário que solicitou.
  * justificativa: Texto explicando o motivo.
  * status: aguardando aprovação, aprovado, recusado.
  * data_solicitacao: Data da solicitação.
  * data_resposta: Data de resposta da coordenação.

## **6. Descrição das Entidades Associativas e Atributos**
### **6.1 MembroTCC**
* **Descrição:** Representa uma tabela intermediária que armazena os vínculos entre as entidades - e, nesse caso, também o papel que o usuário exerce em cada TCC.
* **Atributos:**
  * ID (PK): Identificador único do vínculo entre Usuário e TCC.
  * id_usuario (FK): Referência ao Usuário.
  * id_tcc (FK): Referência ao TCC.
  * papel: Define o papel do usuário naquele TCC (aluno, orientador, coordenador, etc.).
  * data_vinculo: Data do vínculo com o TCC.

### **6.2 MembroBanca**
* **Descrição:** Representa uma tabela intermediária que armazena os vínculos entre os docentes que participam da banca com o TCC.
* **Atributos:**
  * ID (PK): Identificador único do vínculo entre Usuário e Banca.
  * id_banca (FK): Referência à banca.
  * id_usuario (FK): Referência ao membro da banca.
  * papel: Ex: interno, externo, orientador.
  * avaliacao_submetida: Booleano que indica se a avaliação foi enviada.

## **7. Relacionamentos**
### **7.1 Usuario - MembroTCC - TCC**
* **Cardinalidade:** Muitos-para-Muitos (via tabela intermediária MembroTCC).
* **Detalhes:** Cada TCC pode ter vários usuários vinculados, e um usuário pode estar em mais de um TCC (como orientador, por exemplo).

### **7.2 TCC - Documento**
* **Cardinalidade:** Um-para-Muitos.
* **Detalhes:** Cada TCC possui vários documentos relacionados ao seu processo.

### **7.3 Documento - Assinatura**
* **Cardinalidade:** Um-para-Muitos.
* **Detalhes:** Cada documento possui várias assinaturas (por diferentes usuários, em ordem).

### **7.4 TCC - Banca**
* **Cardinalidade:** Um-para-Um.
* **Detalhes:** Cada TCC possui uma banca associada.

### **7.5 Banca - MembroBanca - Usuario**
* **Cardinalidade:** Muitos-para-Muitos (via tabela intermediária MembroBanca).
* **Detalhes:** Cada banca é composta por vários usuários. Um mesmo usuário pode participar de várias bancas.

### **7.6 MembroBanca - Avaliacao**
* **Cardinalidade:** Um-para-Um.
* **Detalhes:** Cada membro de banca pode enviar uma avaliação por TCC.

### **7.7 TCC - Defesa**
* **Cardinalidade:** Um-para-Um.
* **Detalhes:** Cada TCC pode ter uma defesa agendada.

### **7.8 Usuario - Notificacao**
* **Cardinalidade:** Um-para-Muitos.
* **Detalhes:** Um usuário pode receber várias notificações.

### **7.9 Usuario - CodigoAcesso**
* **Cardinalidade:** Um-para-Um.
* **Detalhes:** Cada aluno tem um único código de primeiro acesso válido por vez.

### **7.10 TCC - CancelamentoTCC**
* **Cardinalidade:** Um-para-Um.
* **Detalhes:** Cada TCC pode ter uma solicitação de cancelamento.

### **7.11 TCC - Avaliacao**
* **Cardinalidade:** Um-para-Muitos.
* **Detalhes:** Cada TCC pode ter várias avaliações (que serão, no fim das contas, três).

### **7.12 Usuario - Assinatura**
* **Cardinalidade:** Um-para-Muitos.
* **Detalhes:** Um usuário pode realizar várias assinaturas.

### **7.13 Usuario - CancelamentoTCC**
* **Cardinalidade:** Um-para-Muitos.
* **Detalhes:** Um usuário pode realizar o vários cancelamentos de TCC (já que dependendo do usuário, ele pode participar de diferentes TCCs).

## **8. Conclusão**
O modelo apresentado contempla todos os aspectos previstos no sistema de Gestão de TCCs, com foco na rastreabilidade de ações, integridade dos documentos e automatização do fluxo de trabalho. Este modelo guiará a estruturação do banco de dados relacional, garantindo suporte aos requisitos funcionais e operacionais da aplicação.