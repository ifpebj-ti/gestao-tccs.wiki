# Guia de Segurança e Privacidade

## 1. Objetivo

Este guia apresenta as orientações de segurança e privacidade do Gradusflow — Sistema de Gestão de TCCs.

Seu objetivo é apoiar o desenvolvimento, a manutenção e a operação do sistema, descrevendo:

- Os dados pessoais tratados pela aplicação.
- As regras de acesso às informações.
- As principais ameaças e medidas de proteção.
- As práticas de desenvolvimento seguro.
- Os cuidados com testes, documentos, credenciais e registros técnicos.
- As limitações e definições ainda pendentes.

O documento se aplica à equipe de desenvolvimento, aos responsáveis pelos ambientes e aos usuários que tratam informações por meio do sistema.

As orientações devem ser revisadas quando houver mudanças nos dados coletados, nas permissões, nas integrações ou na infraestrutura.

## 2. Escopo e organização do sistema

O Gradusflow apoia o acompanhamento dos Trabalhos de Conclusão de Curso, incluindo propostas, orientação, documentos, assinaturas, agendamento de defesas e avaliações.

A aplicação possui:

- Interface web desenvolvida com React e Next.js.
- API desenvolvida com C# e ASP.NET Core.
- Banco de dados PostgreSQL.
- Armazenamento de arquivos no Garage, por meio de API compatível com S3.
- Integração de e-mail para comunicações e fluxos de acesso.
- Serviços de observabilidade para métricas, logs e traces.
- Esteira de CI/CD para testes, verificações de segurança e publicação de imagens.

A interface comunica-se com a API, que aplica as regras dos casos de uso e acessa o banco, o armazenamento e os serviços auxiliares.

As principais fronteiras de confiança estão entre o navegador e a API, entre a API e os serviços internos e entre a equipe e os ambientes de execução. Dados recebidos do navegador devem ser validados, mesmo quando a interface já realiza verificações.

## 3. Dados pessoais tratados

O inventário abaixo considera os campos presentes no modelo da aplicação. A existência de um campo não significa que seu preenchimento seja obrigatório em todos os perfis.

| Categoria | Dados previstos | Finalidade |
| --- | --- | --- |
| Identificação e contato | Nome, e-mail, CPF e telefone | Identificar usuários, manter cadastros e permitir comunicações relacionadas ao processo acadêmico. |
| Vínculo institucional | Matrícula, SIAPE, campus, curso, turma, turno, titulação, perfil e situação da conta | Identificar o vínculo institucional e apoiar a organização dos fluxos e das permissões. |
| Informações do TCC | Proposta, título, participantes, orientação, etapas, situação e agendamento de defesa | Acompanhar o desenvolvimento e a conclusão do trabalho. |
| Banca e avaliação | Nome e e-mail dos integrantes, vínculo com a banca, notas, comentários e detalhes da avaliação | Organizar a defesa e registrar sua avaliação. |
| Documentos | Arquivos acadêmicos, documentos gerados e respectivas associações com usuários e TCCs | Formalizar e acompanhar os procedimentos acadêmicos. |
| Assinaturas | Identificação do signatário, documento associado e data da assinatura | Registrar a participação no fluxo de assinatura dos documentos. |
| Autenticação | Hash de senha, códigos de acesso, tokens e informações de validade | Autenticar usuários e permitir recuperação de senha, convites e acesso aos fluxos autorizados. |
| Registros técnicos | Identificadores de requisição, eventos, erros e informações eventualmente capturadas pela infraestrutura | Diagnosticar falhas, acompanhar a operação e investigar incidentes. |

O conteúdo dos documentos e dos campos livres pode conter informações adicionais. Por isso, sua classificação deve considerar também o conteúdo inserido, e não apenas o nome do campo.

### 3.1 Dados pessoais e dados pessoais sensíveis

CPF, matrícula, e-mail e telefone são dados pessoais e exigem proteção. Não são automaticamente dados pessoais sensíveis na definição da LGPD.

Documentos ou textos inseridos pelos usuários podem, entretanto, revelar informações sensíveis, como dados de saúde. Esse conteúdo exige avaliação específica de necessidade, acesso e proteção.

O fluxo acadêmico não deve ser utilizado para coletar informações sensíveis sem necessidade identificada e orientação institucional.

Referência: [LGPD — definição de dados pessoais e sensíveis, art. 5º](https://normas.leg.br/?urn=urn%3Alex%3Abr%3Afederal%3Alei%3A2018-08-14%3B13709%21art5).

## 4. Acesso às informações

O sistema possui os perfis ADMIN, COORDINATOR, SUPERVISOR, ADVISOR, STUDENT, BANKING e LIBRARY.

A autorização deve considerar o perfil, a situação da conta, a operação solicitada e o vínculo com o recurso. Ter uma conta autenticada não deve permitir acesso indiscriminado a cadastros, avaliações ou documentos.

### 4.1 Matriz de acesso de referência

A matriz apresenta o escopo que deve orientar a revisão das permissões. As regras precisam ser verificadas em cada endpoint e caso de uso; esta tabela não constitui comprovação de que todos os fluxos já foram auditados.

| Informação | Acesso previsto |
| --- | --- |
| Dados do próprio cadastro | O próprio usuário, pelos fluxos de perfil; gestão autorizada, conforme a necessidade administrativa e o escopo institucional. |
| Cadastros de outros usuários | Administração e gestão autorizada. Buscas necessárias à formação de equipes ou à orientação devem retornar somente os campos necessários. |
| Informações do TCC | Participantes vinculados e perfis de gestão com atribuição sobre o trabalho, conforme a operação. |
| Documentos acadêmicos | Usuários vinculados ao TCC e perfis autorizados para o procedimento. Não devem ficar disponíveis por acesso anônimo ao armazenamento. |
| Notas e comentários de avaliação | Avaliadores responsáveis pelo registro e demais participantes ou gestores quando o fluxo acadêmico autorizar sua consulta. |
| Registros de assinatura | Signatários e participantes autorizados a consultar o documento associado. |
| Hashes de senha, códigos e tokens | Processamento interno dos serviços que necessitam desses valores. Não devem ser disponibilizados em listagens, relatórios ou logs. |
| Logs e ferramentas administrativas | Responsáveis autorizados pela operação e investigação de falhas, com acesso restrito. |
| Informações institucionais públicas | Apenas os dados expressamente disponibilizados pelos endpoints públicos, como opções de campus e curso. |

### 4.2 Controles observados no código

- Os fluxos de perfil utilizam a identidade da sessão para consultar e alterar os dados próprios.
- As rotas administrativas possuem restrições por perfil.
- A consulta e o download de arquivos pelo fluxo `TccFilesUseCase` verificam conta ativa e vínculo com o TCC, acesso administrativo ou escopo de gestão.
- Nesse fluxo, coordenação, supervisão e biblioteca dependem da correspondência de `CampiCourseId`.
- O download da versão final reutiliza essa verificação de acesso.
- Os uploads de monografia e versão final verificam os vínculos e as permissões correspondentes.

### 4.3 Pontos que exigem revisão contínua

A proteção dos arquivos não comprova a autorização de todos os demais endpoints.

As consultas de usuários, as respostas por e-mail e as listagens devem ser revisadas quanto à necessidade dos campos retornados, ao escopo do solicitante e à possibilidade de enumeração de contas.

Também devem ser revisadas as permissões de consulta de notas e comentários, considerando o momento do processo acadêmico em que essas informações podem ser exibidas.

## 5. Modelagem resumida de ameaças

Os ativos principais são as contas, os dados pessoais, os documentos, as avaliações, os registros de assinatura, as credenciais e a disponibilidade do serviço.

| Categoria | Ameaça | Possível impacto | Controles e tratamento |
| --- | --- | --- | --- |
| Falsificação de identidade | Uso indevido de senha, token, convite ou código de recuperação | Acesso à conta de outra pessoa e realização de ações indevidas | Validação de JWT, proteção da recuperação, códigos de uso único, limitação de tentativas e rotação de credenciais. |
| Adulteração | Alteração de arquivos, avaliações ou registros sem autorização | Perda de integridade do processo acadêmico | Autorização no servidor, validação de entradas e de vínculo, operações atômicas e testes de regressão. |
| Repúdio | Contestação de uma ação ou assinatura | Dificuldade de apuração e rastreabilidade | Registro de usuário e data nos fluxos de assinatura e preservação controlada das evidências necessárias. A abrangência da auditoria deve ser avaliada por fluxo. |
| Divulgação de informações | Exposição de documentos, dados pessoais, tokens ou detalhes internos | Violação de privacidade e comprometimento de contas | Restrição de acesso, respostas de erro genéricas, minimização de dados e revisão dos logs e do armazenamento. |
| Negação de serviço | Excesso de requisições, uploads grandes ou conversões abusivas | Indisponibilidade e consumo excessivo de recursos | Limitação de frequência, limites de requisição e arquivo e restrições na conversão de documentos. |
| Elevação de privilégio | Uso de identificadores ou perfis para agir fora do próprio escopo | Acesso a dados de outro usuário, curso ou TCC | Verificação de perfil, conta ativa, vínculo e escopo institucional no back-end. |

Essa análise é um resumo. A modelagem detalhada deve acompanhar a evolução da arquitetura, das integrações e das funcionalidades.

## 6. Controles mínimos adotados

### 6.1 Autenticação e sessões

- Senhas são tratadas com BCrypt.
- A autenticação utiliza JWT com validação de assinatura, validade, emissor, destinatário e algoritmo.
- A configuração exige chave com tamanho mínimo e rejeita a chave antiga conhecida pelo projeto.
- A validação da sessão consulta informações atuais da conta.
- Alterações de senha, situação, perfis ou escopo institucional podem invalidar sessões anteriores.
- O usuário deve realizar novo login quando sua sessão deixar de ser válida.

Os tokens utilizados pela interface ainda são acessíveis a JavaScript. A adoção de sessão HttpOnly para toda a autenticação permanece como medida a avaliar.

### 6.2 Recuperação e primeiro acesso

- A redefinição exige comprovação protegida após a validação do código.
- O comprovante utiliza cookie HttpOnly, com atributos de segurança definidos para o ambiente.
- Os códigos de recuperação e convite são consumidos de forma atômica para impedir reutilização concorrente.
- A geração dos códigos utiliza fonte criptograficamente segura.
- Os endpoints públicos sensíveis possuem limitação de tentativas.

A lim