# Guia de Testes de Usuário - Sistema de Gestão de TCCs

## Introdução

Este guia tem como objetivo fornecer cenários de teste para validar as funcionalidades do sistema de Gestão de TCCs do IFPE Campus Belo Jardim. Os testes estão escritos utilizando a metodologia **Gherkin**, que facilita a compreensão dos requisitos através de uma linguagem natural e estruturada. **Esse guia é um modelo, foi criado automaticamente a partir das users stories e manual do sistema. São necessários ajustes para funcionalidades e cenários que façam sentido.**

## Sobre o Método Gherkin

Gherkin é uma linguagem de domínio específico que permite descrever comportamentos de software de forma compreensível tanto para técnicos quanto para não-técnicos. A estrutura básica segue o padrão:

- **Funcionalidade (Feature)**: Descrição de alto nível da funcionalidade
- **Cenário (Scenario)**: Situação específica a ser testada
- **Dado (Given)**: Contexto inicial
- **Quando (When)**: Ação executada
- **Então (Then)**: Resultado esperado
- **E (And)**: Continuação de qualquer uma das cláusulas anteriores

---

## 1. Autenticação e Acesso ao Sistema

### Funcionalidade: Login no Sistema

**Como** um usuário do sistema  
**Eu quero** fazer login com minhas credenciais  
**Para** acessar as funcionalidades do sistema de gestão de TCCs

#### Cenário 1.1: Login bem-sucedido como aluno

```gherkin
Dado que estou na página de login do sistema
E possuo credenciais válidas de aluno
Quando eu insiro meu nome de usuário
E insiro minha senha
E clico no botão "Entrar"
Então devo ser redirecionado para o dashboard do aluno
E devo visualizar meu nome e matrícula no cabeçalho
E devo ter acesso às funcionalidades de aluno
```

#### Cenário 1.2: Login bem-sucedido como orientador ✅ 

```gherkin
Dado que estou na página de login do sistema
E possuo credenciais válidas de orientador
Quando eu insiro meu nome de usuário
E insiro minha senha
E clico no botão "Entrar"
Então devo ser redirecionado para o dashboard do orientador
```

#### Cenário 1.3: Login bem-sucedido como Administrador ✅ 

```gherkin
Dado que estou na página de login do sistema
E possuo credenciais válidas de Administrador
Quando eu insiro meu nome de usuário
E insiro minha senha
E clico no botão "Entrar"
Então devo ser redirecionado para o dashboard do Administrador
```

#### Cenário 1.4: Login com credenciais inválidas ✅ 

```gherkin
Dado que estou na página de login do sistema
Quando eu insiro credenciais inválidas
E clico no botão "Entrar"
Então devo ver uma mensagem de erro "Usuário ou senha incorretos"
E devo permanecer na página de login
E não devo ter acesso ao sistema
```

#### Cenário 1.5: Recuperação de senha ✅ 

```gherkin
Dado que estou na página de login do sistema
Quando clico no link "Esqueci minha senha"
E insiro meu e-mail institucional cadastrado
E clico em "Enviar"
Então devo receber um e-mail com instruções para redefinir a senha
E devo ver uma mensagem "E-mail de recuperação enviado com sucesso"
```

---

## 2. Cadastro e Proposta de TCC

### Funcionalidade: Submissão de Proposta de TCC

**Como** um aluno  
**Eu quero** cadastrar minha proposta de TCC  
**Para** iniciar o processo de desenvolvimento do trabalho

#### Cenário 2.1: Cadastro de nova proposta de TCC

```gherkin
Dado que estou autenticado como aluno
E estou na página "Minhas Propostas"
E não possuo nenhuma proposta cadastrada
Quando clico no botão "Nova Proposta"
E preencho o título "Sistema Web para Gestão de Biblioteca"
E preencho o resumo da proposta
E seleciono a área de conhecimento "Engenharia de Software"
E adiciono palavras-chave "sistema web, biblioteca, gestão"
E seleciono o tipo de TCC "Desenvolvimento de Software"
E clico em "Salvar Proposta"
Então devo ver uma mensagem "Proposta criada com sucesso"
E a proposta deve aparecer com status "Rascunho"
```

#### Cenário 2.2: Edição de proposta em rascunho

```gherkin
Dado que estou autenticado como aluno
E possuo uma proposta com status "Rascunho"
Quando acesso a proposta
E clico em "Editar"
E altero o título para "Sistema Web para Gestão de Biblioteca Escolar"
E atualizo o resumo
E clico em "Salvar"
Então as alterações devem ser salvas
E devo ver uma mensagem "Proposta atualizada com sucesso"
```

#### Cenário 2.3: Submissão de proposta para análise

```gherkin
Dado que estou autenticado como aluno
E possuo uma proposta completa com status "Rascunho"
Quando acesso a proposta
E verifico que todos os campos obrigatórios estão preenchidos
E faço upload do documento de proposta em PDF
E clico em "Enviar para Análise"
Então o status da proposta deve mudar para "Aguardando Análise"
E devo ver uma mensagem "Proposta enviada para análise"
E não devo mais poder editar a proposta
```

#### Cenário 2.4: Tentativa de submissão sem documento anexo

```gherkin
Dado que estou autenticado como aluno
E possuo uma proposta em rascunho
Quando preencho todos os campos
Mas não faço upload do documento de proposta
E clico em "Enviar para Análise"
Então devo ver uma mensagem de erro "É obrigatório anexar o documento da proposta em PDF"
E a proposta deve permanecer com status "Rascunho"
```

---

## 3. Solicitação e Definição de Orientador

### Funcionalidade: Gestão de Orientação

**Como** um aluno  
**Eu quero** solicitar um orientador para meu TCC  
**Para** ter acompanhamento durante o desenvolvimento

#### Cenário 3.1: Solicitação de orientador

```gherkin
Dado que estou autenticado como aluno
E tenho uma proposta com status "Aprovada"
E estou na página de detalhes da proposta
Quando clico em "Solicitar Orientador"
E visualizo a lista de orientadores disponíveis
E seleciono o orientador "Prof. Dr. João Silva"
E adiciono uma mensagem de solicitação
E clico em "Enviar Solicitação"
Então a solicitação deve ser enviada ao orientador
E devo ver uma mensagem "Solicitação enviada com sucesso"
E o status deve mudar para "Aguardando Aceite do Orientador"
```

#### Cenário 3.2: Aceite de orientação pelo professor

```gherkin
Dado que estou autenticado como orientador
E recebi uma solicitação de orientação
E estou na página "Solicitações Pendentes"
Quando clico na solicitação para visualizar detalhes
E leio a proposta do aluno
E a proposta está alinhada com minha área de atuação
E clico em "Aceitar Orientação"
E adiciono uma mensagem de boas-vindas
E clico em "Confirmar"
Então devo ser definido como orientador do TCC
E o aluno deve receber uma notificação de aceite
E o TCC deve aparecer na minha lista "Orientações Ativas"
```

#### Cenário 3.3: Recusa de orientação pelo professor

```gherkin
Dado que estou autenticado como orientador
E recebi uma solicitação de orientação
Quando visualizo os detalhes da solicitação
E não tenho disponibilidade para orientar
E clico em "Recusar"
E informo o motivo "Número máximo de orientandos atingido"
E clico em "Confirmar"
Então a solicitação deve ser recusada
E o aluno deve receber uma notificação com o motivo
E o aluno deve poder solicitar outro orientador
```

#### Cenário 3.4: Solicitação de coorientador

```gherkin
Dado que estou autenticado como aluno
E já possuo um orientador definido
Quando clico em "Solicitar Coorientador"
E seleciono um professor
E justifico a necessidade de coorientação
E clico em "Enviar Solicitação"
Então a solicitação deve ser enviada ao professor e ao orientador
E ambos devem aprovar para que o coorientador seja definido
```

---

## 4. Gestão de Bancas

### Funcionalidade: Agendamento e Composição de Bancas

**Como** um coordenador ou orientador  
**Eu quero** agendar e compor bancas examinadoras  
**Para** avaliar os TCCs dos alunos

#### Cenário 4.1: Criação de banca examinadora

```gherkin
Dado que estou autenticado como coordenador
E existe um TCC pronto para defesa
Quando acesso a página "Agendar Banca"
E seleciono o TCC do aluno "Maria Santos"
E defino a data "15/12/2025"
E defino o horário "14:00"
E defino o local "Sala de Reuniões 1"
E seleciono o orientador "Prof. Dr. João Silva" (membro nato)
E adiciono o examinador interno "Prof. Dr. Pedro Oliveira"
E adiciono o examinador externo "Prof. Dr. Carlos Souza - UFPE"
E clico em "Criar Banca"
Então a banca deve ser criada com sucesso
E todos os membros devem receber notificação por e-mail
E o aluno deve ser notificado sobre data, horário e local
```

#### Cenário 4.2: Alteração de data da banca

```gherkin
Dado que estou autenticado como coordenador
E existe uma banca agendada
Quando acesso os detalhes da banca
E clico em "Alterar Data/Horário"
E seleciono nova data "20/12/2025"
E seleciono novo horário "15:30"
E informo a justificativa "Conflito de agenda de um dos examinadores"
E clico em "Salvar Alteração"
Então a data deve ser atualizada
E todos os envolvidos devem receber notificação da mudança
```

#### Cenário 4.3: Substituição de membro da banca

```gherkin
Dado que estou autenticado como coordenador
E existe uma banca já composta
Quando um examinador não pode mais participar
E acesso a banca para editar
E removo o examinador "Prof. Dr. Pedro Oliveira"
E adiciono novo examinador "Profa. Dra. Ana Costa"
E informo o motivo da substituição
E clico em "Atualizar Banca"
Então a composição deve ser atualizada
E o novo membro deve receber notificação
E o membro removido deve ser notificado
```

#### Cenário 4.4: Confirmação de presença na banca

```gherkin
Dado que estou autenticado como professor
E fui convidado para participar de uma banca
Quando acesso minhas "Bancas Pendentes"
E visualizo os detalhes da banca
E a data está adequada à minha agenda
E clico em "Confirmar Presença"
Então minha presença deve ser registrada
E o coordenador deve receber confirmação
```

---

## 5. Avaliação e Lançamento de Notas

### Funcionalidade: Avaliação de TCCs

**Como** um membro de banca  
**Eu quero** avaliar e atribuir nota ao TCC  
**Para** registrar o resultado da defesa

#### Cenário 5.1: Lançamento de nota individual por examinador

```gherkin
Dado que estou autenticado como examinador
E participei de uma banca de defesa
E estou na página "Minhas Bancas"
Quando acesso a banca realizada
E clico em "Avaliar TCC"
E preencho os critérios de avaliação:
  | Fundamentação Teórica | 8.5 |
  | Metodologia | 9.0 |
  | Resultados | 8.0 |
  | Apresentação | 9.5 |
  | Arguição | 8.5 |
E adiciono comentários e observações
E clico em "Enviar Avaliação"
Então minha avaliação deve ser registrada
E a nota deve ser calculada automaticamente
```

#### Cenário 5.2: Cálculo da nota final

```gherkin
Dado que todos os membros da banca lançaram suas notas
E as notas são:
  | Orientador | 9.0 |
  | Examinador 1 | 8.5 |
  | Examinador 2 | 8.0 |
Quando o sistema calcula a média
Então a nota final deve ser 8.5
E o resultado deve ser "Aprovado"
E o aluno deve ser notificado
```

#### Cenário 5.3: Registro de aprovação com restrições

```gherkin
Dado que estou autenticado como presidente da banca
E a defesa foi realizada
Quando a banca decide aprovar com correções
E seleciono "Aprovado com Restrições"
E listo as correções necessárias:
  | Ajustar formatação das referências |
  | Corrigir erros ortográficos no capítulo 3 |
  | Incluir análise estatística dos resultados |
E defino prazo para correções "30 dias"
E clico em "Registrar Resultado"
Então o resultado deve ser salvo
E o aluno deve receber a lista de correções
E o orientador deve acompanhar as correções
```

#### Cenário 5.4: Reprovação de TCC

```gherkin
Dado que estou autenticado como presidente da banca
E a defesa não atingiu os critérios mínimos
Quando seleciono "Reprovado"
E registro a justificativa da reprovação
E clico em "Registrar Resultado"
Então o resultado deve ser "Reprovado"
E o aluno deve ser notificado
E o sistema deve registrar que o aluno pode apresentar nova proposta
```

---

## 6. Acompanhamento e Cronograma

### Funcionalidade: Gestão de Cronograma e Entregas

**Como** um aluno  
**Eu quero** acompanhar o cronograma do meu TCC  
**Para** cumprir os prazos estabelecidos

#### Cenário 6.1: Visualização de cronograma

```gherkin
Dado que estou autenticado como aluno
E meu TCC está em desenvolvimento
Quando acesso a página "Meu TCC"
E clico na aba "Cronograma"
Então devo visualizar todas as etapas:
  | Submissão da Proposta | Concluída | 15/03/2025 |
  | Aprovação da Proposta | Concluída | 22/03/2025 |
  | Desenvolvimento | Em Andamento | 15/11/2025 |
  | Entrega da Versão Preliminar | Pendente | 01/12/2025 |
  | Defesa | Pendente | 15/12/2025 |
E devo ver indicadores visuais de status de cada etapa
```

#### Cenário 6.2: Submissão de versão preliminar

```gherkin
Dado que estou autenticado como aluno
E o prazo de entrega da versão preliminar está próximo
Quando acesso "Meu TCC"
E clico em "Enviar Versão Preliminar"
E faço upload do arquivo PDF
E adiciono observações para o orientador
E clico em "Enviar"
Então o arquivo deve ser enviado
E o orientador deve receber notificação
E a data de envio deve ser registrada
```

#### Cenário 6.3: Feedback do orientador sobre versão preliminar

```gherkin
Dado que estou autenticado como orientador
E recebi a versão preliminar de um orientando
Quando acesso o TCC
E baixo o documento para análise
E clico em "Enviar Feedback"
E escrevo os comentários e sugestões
E marco correções necessárias
E clico em "Enviar ao Aluno"
Então o aluno deve receber o feedback
E deve poder fazer as correções solicitadas
```

#### Cenário 6.4: Notificação de prazo próximo

```gherkin
Dado que estou autenticado como aluno
E existe um prazo se aproximando em 7 dias
Quando o sistema verifica os prazos pendentes
Então devo receber uma notificação no sistema
E devo receber um e-mail de lembrete
E a notificação deve conter:
  | Descrição da entrega |
  | Data limite |
  | Ações necessárias |
```

---

## 7. Repositório de TCCs e Documentos

### Funcionalidade: Gestão de Documentos e Versões

**Como** um aluno  
**Eu quero** fazer upload e gerenciar versões do meu TCC  
**Para** manter um histórico organizado do trabalho

#### Cenário 7.1: Upload de versão do documento

```gherkin
Dado que estou autenticado como aluno
E estou na página do meu TCC
Quando clico em "Versões do Documento"
E clico em "Nova Versão"
E faço upload do arquivo "TCC_v2.0.pdf"
E adiciono descrição "Segunda versão com correções do orientador"
E marco como "Versão Preliminar"
E clico em "Enviar"
Então o arquivo deve ser armazenado
E deve aparecer no histórico de versões
E a data de upload deve ser registrada
```

#### Cenário 7.2: Download de versão específica

```gherkin
Dado que estou autenticado como orientador
E estou visualizando as versões de um TCC
Quando visualizo o histórico de versões
E clico no botão de download da "Versão 1.5"
Então o arquivo deve ser baixado
E devo poder compará-lo com outras versões
```

#### Cenário 7.3: Upload da versão final

```gherkin
Dado que estou autenticado como aluno
E meu TCC foi aprovado pela banca
E fiz todas as correções solicitadas
Quando acesso "Versões do Documento"
E clico em "Enviar Versão Final"
E faço upload do arquivo final corrigido
E marco como "Versão Final"
E assino o termo de autorização de publicação
E clico em "Enviar Versão Final"
Então a versão deve ser registrada como final
E o TCC deve ficar disponível no repositório institucional
E não devo mais poder fazer upload de novas versões
```

#### Cenário 7.4: Upload de documentos complementares

```gherkin
Dado que estou autenticado como aluno
E estou na página do meu TCC
Quando clico em "Documentos Complementares"
E faço upload de anexos:
  | Código-fonte do sistema |
  | Manual de usuário |
  | Artigo publicado |
E clico em "Salvar Anexos"
Então os documentos devem ser armazenados
E devem ficar vinculados ao TCC
```

---

## 8. Relatórios e Dashboard

### Funcionalidade: Visualização de Relatórios

**Como** um coordenador  
**Eu quero** visualizar relatórios gerenciais  
**Para** acompanhar o andamento dos TCCs

#### Cenário 8.1: Dashboard do coordenador

```gherkin
Dado que estou autenticado como coordenador
Quando acesso o dashboard
Então devo visualizar:
  | Total de TCCs em andamento | 45 |
  | TCCs aguardando aprovação de proposta | 8 |
  | Bancas agendadas este mês | 12 |
  | TCCs concluídos no semestre | 23 |
  | Orientadores com vagas disponíveis | 15 |
E devo ver gráficos com estatísticas
```

#### Cenário 8.2: Relatório de TCCs por orientador

```gherkin
Dado que estou autenticado como coordenador
E estou na página "Relatórios"
Quando seleciono "Relatório por Orientador"
E seleciono o período "2025.1"
E clico em "Gerar Relatório"
Então devo ver uma lista com:
  | Nome do Orientador |
  | Número de Orientações Ativas |
  | Número de TCCs Concluídos |
  | Média de Notas dos TCCs |
E devo poder exportar em PDF ou Excel
```

#### Cenário 8.3: Relatório de bancas realizadas

```gherkin
Dado que estou autenticado como coordenador
Quando gero o relatório de bancas do período
E filtro por "Bancas Realizadas"
E seleciono o semestre "2025.2"
Então devo visualizar:
  | Data da banca |
  | Nome do aluno |
  | Título do TCC |
  | Composição da banca |
  | Resultado |
  | Nota final |
```

#### Cenário 8.4: Dashboard do aluno

```gherkin
Dado que estou autenticado como aluno
Quando acesso meu dashboard
Então devo visualizar:
  | Status atual do TCC |
  | Próximas entregas e prazos |
  | Últimas interações com orientador |
  | Notificações pendentes |
  | Progresso percentual do TCC |
```

---

## 9. Aprovação de Propostas

### Funcionalidade: Análise de Propostas pela Coordenação

**Como** um coordenador  
**Eu quero** analisar e aprovar propostas de TCC  
**Para** garantir que atendem aos requisitos

#### Cenário 9.1: Aprovação de proposta

```gherkin
Dado que estou autenticado como coordenador
E existe uma proposta aguardando análise
Quando acesso "Propostas Pendentes"
E clico na proposta para visualizar
E verifico que está bem fundamentada
E está adequada às normas do curso
E clico em "Aprovar Proposta"
E adiciono comentários "Proposta bem estruturada, aprovada"
E clico em "Confirmar Aprovação"
Então o status deve mudar para "Aprovada"
E o aluno deve ser notificado
E o aluno deve poder solicitar orientador
```

#### Cenário 9.2: Reprovação de proposta

```gherkin
Dado que estou autenticado como coordenador
E estou analisando uma proposta
Quando identifico problemas na proposta
E clico em "Reprovar"
E seleciono os motivos:
  | Tema muito abrangente |
  | Falta de objetivos claros |
  | Metodologia inadequada |
E adiciono sugestões de melhoria
E clico em "Confirmar Reprovação"
Então o status deve mudar para "Reprovada"
E o aluno deve receber feedback detalhado
E o aluno deve poder resubmeter após correções
```

#### Cenário 9.3: Solicitação de ajustes na proposta

```gherkin
Dado que estou autenticado como coordenador
E a proposta tem potencial mas precisa de ajustes
Quando clico em "Solicitar Ajustes"
E listo os pontos que devem ser revisados
E clico em "Enviar Solicitação"
Então o status deve mudar para "Em Revisão"
E o aluno deve receber a lista de ajustes
E o aluno deve poder reenviar a proposta corrigida
```

---

## 10. Gestão de Usuários e Permissões

### Funcionalidade: Administração de Usuários

**Como** um administrador  
**Eu quero** gerenciar usuários e suas permissões  
**Para** controlar o acesso ao sistema

#### Cenário 10.1: Cadastro de novo usuário

```gherkin
Dado que estou autenticado como administrador
E estou na página "Gerenciar Usuários"
Quando clico em "Novo Usuário"
E seleciono o tipo 
E preencho os dados e clico em Cadastrar Usuário
Então o usuário deve ser criado
```

#### Cenário 10.2: Listar os usuários ❌

```gherkin
Dado que estou autenticado como administrador
E estou na página "Gerenciar Usuários"
Devo ser capaz de listar os usuários
```

#### Cenário 10.3: Alterar perfil do usuário ❌

```gherkin
Dado que estou autenticado como administrador
E estou na página "Gerenciar Usuários"
Devo ser capaz de listar os usuários
E quando selecionar determinado usuário
Devo ser capaz de alterar o perfil do mesmo
Quando clico no botão salvar, a alteração é feita.
```

#### Cenário 10.4: Desativação de usuário ❌

```gherkin
Dado que estou autenticado como administrador
E um usuário se desligou do curso ou campus
Quando acesso o perfil do usuário
E clico em "Desativar Usuário"
E confirmo a ação
Então o usuário deve ser desativado
E não deve mais conseguir acessar o sistema
E seus dados devem ser mantidos para histórico
```

#### Cenário 10.5: Alteração de senha do usuário admin padrão ❌

```gherkin
Dado que estou autenticado como administrador padrão (dev-test)
Quando acesso o perfil do usuário
Devo ter a opção de mudar a senha padrão inicial
Deve abrir um formulário para edição de senha
E confirmo a ação
Então a senha do usuário deve ser atualizada
E não deve mais conseguir acessar o sistema com a senha antiga
```
---

## 11. Gestão de Campis e Cursos

### Funcionalidade: Administração de campis e cursos

**Como** um administrador  
**Eu quero** gerenciar campus e cursos  
**Para** controlar o acesso ao sistema

#### Cenário 11.1: Cadastro de novo campus ❌

```gherkin
Dado que estou autenticado como administrador 
E estou na página Inicial
Quando clico em "Novo Campus"
E preencho os dados do campus
Então o campus deve ser criado
```

#### Cenário 11.2: Listar os campus ❌

```gherkin
Dado que estou autenticado como administrador
E estou na página "Gerenciar Campus"
Devo ser capaz de listar os Campus
```

#### Cenário 11.3: Alterar campus ❌

```gherkin
Dado que estou autenticado como administrador
E estou na página "Gerenciar Campus"
Devo ser capaz de listar os Campus
E quando selecionar determinado campus
Devo ser capaz de alterar o nome do mesmo
Quando clico no botão salvar, a alteração é feita.
```

#### Cenário 11.4: Cadastro de novo curso em um campus ❌

```gherkin
Dado que estou autenticado como administrador 
E estou na página Inicial
 estou na página "Gerenciar Campus"
Devo ser capaz de listar os Campus
E quando selecionar determinado campus
Devo ser capaz de criar um novo curso no campus
Quando clico no botão salvar, a alteração é feita.
```

---

## 12. Notificações e Alertas

### Funcionalidade: Sistema de Notificações

**Como** um usuário do sistema  
**Eu quero** receber notificações sobre eventos importantes  
**Para** me manter informado sobre o andamento do TCC

#### Cenário 12.1: Notificação de nova mensagem

```gherkin
Dado que estou autenticado no sistema
Quando meu orientador envia uma mensagem
Então devo receber uma notificação no sistema
E devo receber um e-mail
E a notificação deve aparecer no sino de notificações
E deve conter:
  | Remetente |
  | Assunto |
  | Data/hora |
```

#### Cenário 12.2: Notificação de banca agendada

```gherkin
Dado que sou um aluno com banca agendada
Quando a banca é criada pelo coordenador
Então devo receber notificação imediata
E devo receber e-mail com:
  | Data e horário da banca |
  | Local |
  | Composição da banca |
  | Orientações para a defesa |
```

#### Cenário 12.3: Lembrete de prazo próximo

```gherkin
Dado que tenho um prazo se aproximando
Quando faltam 7 dias para o prazo
Então devo receber um lembrete
E quando faltam 3 dias devo receber outro lembrete
E quando faltar 1 dia devo receber um alerta urgente
```

---

## 13. Exportação e Impressão

### Funcionalidade: Geração de Documentos Oficiais

**Como** um usuário  
**Eu quero** gerar documentos oficiais  
**Para** ter comprovantes impressos

#### Cenário 13.1: Geração de ata de defesa

```gherkin
Dado que estou autenticado como coordenador
E uma banca foi realizada com sucesso
Quando acesso os detalhes da banca
E clico em "Gerar Ata de Defesa"
Então deve ser gerado um PDF com:
  | Dados do aluno |
  | Título do TCC |
  | Data, horário e local |
  | Composição da banca |
  | Nota final |
  | Resultado |
  | Assinaturas digitais ou campos para assinatura |
```

#### Cenário 13.2: Certificado de participação em banca

```gherkin
Dado que estou autenticado como professor
E participei de uma banca como examinador
Quando acesso "Minhas Bancas"
E clico em uma banca concluída
E clico em "Gerar Certificado"
Então deve ser gerado um certificado de participação
E deve estar assinado digitalmente pela coordenação
```

#### Cenário 13.3: Relatório individual de TCC

```gherkin
Dado que estou autenticado como aluno
E meu TCC foi concluído
Quando clico em "Gerar Relatório Final"
Então deve ser gerado um PDF contendo:
  | Histórico completo do TCC |
  | Proposta inicial |
  | Orientador e coorientador |
  | Banca examinadora |
  | Nota final |
  | Observações |
```

---

## Considerações Finais

Este guia de testes cobre os principais fluxos do sistema de Gestão de TCCs. Recomenda-se:

1. **Executar os testes na ordem apresentada** para garantir que funcionalidades básicas estejam operacionais antes de testar funcionalidades avançadas
2. **Documentar todos os bugs encontrados** com capturas de tela e passos para reprodução
3. **Realizar testes em diferentes navegadores** (Chrome, Firefox, Edge, Safari)
4. **Testar em dispositivos móveis** para verificar a responsividade
5. **Validar as regras de negócio** específicas do curso e da instituição
6. **Testar integrações** com sistemas externos (e-mail, repositório institucional, etc.)

### Perfis de Teste Sugeridos

- **Aluno**: Estudante que desenvolve TCC
- **Orientador**: Professor que orienta TCCs
- **Coordenador**: Gerencia todo o processo de TCCs
- **Examinador**: Professor que participa de bancas
- **Administrador**: Gerencia usuários e configurações do sistema


### Critérios de Aceitação Gerais

- Todos os formulários devem validar campos obrigatórios
- Mensagens de erro devem ser claras e orientativas
- Todas as ações importantes devem gerar notificações
- O sistema deve ser responsivo em diferentes dispositivos
- Documentos em PDF devem ser gerados corretamente
- E-mails devem ser enviados com as informações corretas
- Prazos devem ser respeitados e alertas enviados adequadamente

---

**Versão do Documento**: 1.0  
**Data de Criação**: 15/11/2025  
**Responsável**: Equipe de TI - IFPE Campus Belo Jardim  
**Baseado em**: Manual do Usuário e User Stories do sistema gestao-tccs