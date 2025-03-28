## 1. Introdução

### 1.1 Contexto
O processo de gestão de Trabalhos de Conclusão de Curso (TCC) no ambiente acadêmico ainda depende de muitos fluxos manuais, como o envio de documentos por e-mail, assinatura física de documentos e a organização de arquivos físicos e digitais. Isso gera ineficiência e atrasos, impactando o andamento das orientações e as interações entre alunos, orientadores, coordenadores e outros envolvidos. A digitalização desse processo por meio de uma plataforma integrada permitirá otimizar o fluxo de documentos e facilitar a gestão das defesas e avaliações dos TCCs.

### 1.2 Visão Geral do Projeto
Este projeto visa desenvolver uma plataforma digital para a gestão de TCCs, com funcionalidades de digitalização de documentos, autopreenchimento e assinatura eletrônica, além de agendamento de defesas, controle de prazos e notificações automatizadas. A ferramenta também permitirá o gerenciamento das orientações e das interações entre alunos, orientadores, bancas, coordenadores e outros stakeholders, com integração para automação de processos e maior organização.

## 2. Objetivos do Projeto

### 2.1 Objetivo Geral
Desenvolver uma plataforma de gestão de TCCs que automatize e facilite o processo de organização, assinatura de documentos, agendamento de defesas e controle de prazos, melhorando a comunicação entre alunos, orientadores e coordenadores, além de facilitar o acompanhamento e a conclusão dos TCCs.

### 2.2 Objetivos Específicos (SMART)

| Objetivo     | Descrição  |
|--------------|-----------|
| **Específico** | Criar uma interface que permita o cadastro de orientadores e orientandos, a gestão de documentos de TCC e a digitalização do processo, com a opção de assinatura eletrônica via API sou.gov. |
| **Mensurável** | Implementar funcionalidades que permitam a digitalização e assinatura de documentos com 100% de automação e envio de notificações por e-mail para todas as partes envolvidas. |
| **Atingível** | Concluir o desenvolvimento do MVP em até 6 meses, dividindo o trabalho em sprints semanais para garantir a entrega contínua de funcionalidades. |
| **Relevante** | Implementar a digitalização e assinatura dos documentos, o agendamento das defesas, e a criação de notificações automáticas, reduzindo a dependência de fluxos manuais e aumentando a eficiência do processo. |
| **Temporal** | Finalizar o MVP e realizar testes com usuários finais até o final do quinto mês, seguido de ajustes e melhorias com base no feedback dos usuários até o final do sexto mês. |

## 3. Justificativa do Projeto

A implementação de uma plataforma de gestão de TCCs traz os seguintes benefícios:

- **Redução de documentos manuais**: Elimina a necessidade de anexos e assinaturas físicas, integrando as assinaturas e a documentação no sistema digital.
- **Automação de processos**: O sistema permite o autopreenchimento de documentos e a assinatura digital, garantindo mais rapidez e segurança na tramitação de documentos.
- **Agendamento e notificações automáticas**: Facilita o agendamento de defesas presenciais ou online, com notificações automáticas para todas as partes envolvidas (alunos, orientadores, bancas e coordenadores).
- **Armazenamento e organização centralizada**: Utiliza integração com o Google Drive para o armazenamento e manipulação de documentos, mantendo tudo centralizado e acessível.

## 4. Stakeholders

### 4.1 Identificação de Stakeholders

| Stakeholder             | Descrição                                  | Interesses                                              |
|-------------------------|--------------------------------------------|---------------------------------------------------------|
| **Alunos**              | Usuários principais que utilizam a plataforma para submeter documentos, visualizar prazos e agendar defesas. | Concluir o TCC de forma eficiente, com acompanhamento contínuo e dentro do prazo. |
| **Orientadores**        | Professores responsáveis pelo acompanhamento dos alunos e revisão dos documentos. | Gerenciar o andamento dos TCCs dos orientandos e assinar os documentos necessários. |
| **Banca**               | Professores responsáveis pela avaliação do TCC, podendo ser internos ou externos. | Participar da avaliação do TCC, assinando documentos de avaliação. |
| **Coordenadores**       | Responsáveis pela supervisão geral do processo de TCC, acompanhamento de prazos e gestão dos agendamentos. | Garantir que todos os TCCs sejam acompanhados, avaliados e entregues conforme as normas do curso. |
| **Bibliotecária**       | Responsável por analisar o TCC final, realizar o depósito do TCC na biblioteca e gerar recibos de entrega. | Garantir que o TCC final seja corretamente depositado e armazenado. |
| **Desenvolvedores**     | Equipe responsável pelo desenvolvimento e manutenção da plataforma. | Criar uma plataforma funcional, eficiente e fácil de usar, atendendo às necessidades de todos os stakeholders. |

## 5. Escopo do Projeto

### 5.1 Escopo Inclusões

- **Cadastro de usuários**: Cadastro de alunos, orientadores, coordenadores e bancas, com controle de ativação e desativação de usuários.
- **Digitalização de documentos**: Autopreenchimento e assinatura digital de documentos com integração da API sou.gov para assinatura de documentos.
- **Agendamento de defesas**: Funcionalidade para agendamento de defesas presenciais ou online, com notificações automáticas uma semana antes do evento.
- **Fluxo de documentos**: Criação de pastas digitais para cada orientação, movimentação de documentos entre "Orientações em Andamento" e "Orientações Concluídas", conforme o status do TCC.
- **Notificações**: Envio de notificações via e-mail para todas as partes envolvidas nos prazos e etapas do TCC.
- **Armazenamento e manipulação de arquivos**: Integração com o Google Drive para o armazenamento e manipulação dos documentos do TCC.

### 5.2 Escopo Exclusões

- **Integração com outros sistemas de gestão acadêmica**: A plataforma não terá integração com sistemas de ERP ou CRM existentes.
- **Controle financeiro ou fiscal dos TCCs**: O sistema não incluirá funcionalidades relacionadas ao controle financeiro ou fiscal dos TCCs.
- **Análises avançadas de dados**: Funcionalidades de análise de dados além da gestão e acompanhamento dos TCCs não serão abordadas no escopo inicial.

## 6. Conclusão

A criação de uma plataforma para a gestão digital de TCCs proporcionará uma solução eficiente para a organização de documentos, agendamento de defesas e gestão do progresso dos TCCs. A automação de processos, a digitalização de documentos e a centralização de informações permitirão um controle mais ágil e eficaz do processo de TCC, beneficiando alunos, orientadores, coordenadores e bibliotecárias, e reduzindo o uso de métodos manuais e ineficientes. O projeto segue uma abordagem clara com objetivos SMART e entrega contínua de funcionalidades, visando garantir o sucesso da implementação.

