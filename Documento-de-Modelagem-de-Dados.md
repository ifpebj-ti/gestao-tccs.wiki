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
abcdefghijk

## **5. Descrição das Entidades e Atributos**
abcdefghijk

## **6. Relacionamentos**
abcdefghijk

## **7. Conclusão**
abcdefghijk