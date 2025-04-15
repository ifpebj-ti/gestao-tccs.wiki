## 1. Introdução
A modelagem de ameaças é uma etapa fundamental no desenvolvimento seguro de sistemas, permitindo identificar, analisar e mitigar possíveis vulnerabilidades desde as fases iniciais do projeto. Neste documento, foi aplicada a metodologia STRIDE, desenvolvida pela Microsoft, que classifica as ameaças em seis categorias: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service e Elevation of Privilege. Utilizando a ferramenta Threat Dragon, foi criado um modelo visual do sistema "Gestão de TCCs", no qual cada componente (atores, processos, fluxos de dados e armazenamentos) foi analisado individualmente quanto às ameaças que pode sofrer, com a proposta de cenários e mitigações adequadas para cada caso.

## 2. Diagrama de Modelagem de Ameaças
A seguir, apresenta-se o diagrama de modelagem de ameaças elaborado na ferramenta Threat Dragon. O modelo representa os principais componentes do sistema "Gestão de TCCs", incluindo atores, processos, fluxos de dados, armazenamentos e limites de confiança. Com base nessa estrutura, foram identificadas e categorizadas ameaças segundo a metodologia STRIDE.
![Diagrama de Modelagem de Ameaças](https://github.com/ifpebj-ti/gestao-tccs/blob/main/documentation/modelo_ameacas_gestao_tccs.png)

## 3. Identificação dos componentes do sistema
A modelagem de ameaças do sistema "Gestão de TCCs" inicia-se com a identificação dos principais componentes que compõem sua arquitetura. Os elementos foram organizados de forma a representar os papéis e as interações mais relevantes para o funcionamento e a segurança da aplicação:

* Usuário: Representa todos os perfis de acesso ao sistema (alunos, orientadores, membros da banca, coordenadores, secretaria), unificados como um único ator externo responsável por interagir com a interface principal da plataforma.
* Frontend Web: Camada de apresentação do sistema, acessada via navegador, responsável por exibir informações, coletar dados e interagir com o backend por meio de requisições HTTP.
* Backend API: Núcleo da lógica de negócio da aplicação. Recebe requisições do frontend, processa dados, acessa o banco de dados e se comunica com APIs externas.
* API Google Drive: Serviço externo utilizado para armazenar e gerenciar documentos vinculados ao TCC, como propostas, atas e avaliações.
* API Google Calendar: Serviço de agenda utilizado para criar eventos de defesa de TCC e enviar convites aos participantes, integrando datas, horários e links de videoconferência.
* API SouGov: Interface utilizada para a assinatura digital de documentos, garantindo autenticidade e validade jurídica ao processo.
* Banco de Dados PostgreSQL: Componente responsável pelo armazenamento persistente de dados do sistema, incluindo informações de usuários, TCCs, documentos, logs e permissões de acesso.

## 4. Análise de Ameaças (STRIDE)
### 4.1. S – Spoofing (Falsificação de Identidade)
Ocorre quando um agente malicioso se passa por outro usuário ou sistema, geralmente para obter acesso não autorizado.