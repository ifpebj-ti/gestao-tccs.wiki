# Guia de Segurança e Privacidade

## 1. Objetivo e abrangência

Este guia apresenta os cuidados de segurança e privacidade do Gradusflow — Sistema de Gestão de TCCs. Orienta o desenvolvimento, a revisão, a utilização e a operação da aplicação, com atenção à proteção dos dados pessoais e dos documentos acadêmicos.

O escopo compreende a interface web, a API, o banco PostgreSQL, o armazenamento de arquivos no Garage, as integrações de e-mail e os serviços de automação e observabilidade.

O documento diferencia os controles presentes no projeto das orientações e medidas que ainda precisam de configuração, validação ou definição institucional. Sua existência não comprova, isoladamente, conformidade integral com a LGPD ou segurança do ambiente implantado.

## 2. Dados tratados pelo sistema

O sistema utiliza informações necessárias ao acompanhamento dos trabalhos de conclusão de curso e à identificação dos participantes.

A presença de um campo no modelo de dados não significa que seu preenchimento seja necessário para todos os perfis.

| Categoria | Exemplos presentes no sistema | Finalidade |
| --- | --- | --- |
| Identificação e contato | Nome, e-mail, CPF e telefone | Identificar participantes, manter cadastros e permitir comunicações relacionadas aos fluxos acadêmicos |
| Vínculo institucional | Matrícula, SIAPE, campus, curso, turma, turno, titulação e perfil | Associar usuários às atividades e ao contexto institucional |
| Informações acadêmicas | Propostas, título do TCC, participantes, orientação, etapas, solicitações e agendamentos | Acompanhar o desenvolvimento e a tramitação do TCC |
| Documentos | Monografias, versões finais, formulários e documentos vinculados ao TCC | Permitir submissão, análise, assinatura e acompanhamento documental |
| Banca e avaliação | Nome e e-mail dos avaliadores, notas, comentários e detalhes de avaliação | Organizar a defesa e registrar seus resultados |
| Assinaturas | Identificação do signatário, documento e data da assinatura | Registrar a participação do usuário no fluxo de assinatura |
| Autenticação | Hash de senha, códigos de acesso, convites e tokens | Autenticar usuários e controlar sessões e operações específicas |
| Registros técnicos | Identificadores, eventos, erros, métricas e traces; metadados de acesso conforme a configuração | Diagnosticar falhas e acompanhar o funcionamento dos serviços |

### 2.1 Dados pessoais e conteúdo sensível

Nome, CPF, e-mail, telefone e identificadores institucionais são dados pessoais. Dados pessoais sensíveis possuem classificação específica na LGPD; um dado não se torna sensível apenas por ser confidencial.

Documentos e campos de texto livre podem conter informações sensíveis ou dados de terceiros. Por isso:

- Não inserir dados de saúde, biometria ou outras informações sensíveis sem necessidade institucional definida.
- Não anexar documentos pessoais que não sejam exigidos pelo processo acadêmico.
- Revisar arquivos e comentários antes do envio.
- Tratar documentos acadêmicos como conteúdo de acesso restrito enquanto não houver autorização específica para divulgação.
- Não presumir que o envio de uma versão final autoriza sua publicação pública.

## 3. Perfis e acesso às informações

A autorização deve combinar o perfil do usuário com o vínculo ao recurso e o escopo institucional. Estar autenticado não deve ser suficiente para consultar qualquer cadastro ou documento.

### 3.1 Matriz de acesso de referência

A tabela apresenta a política de acesso esperada. Sua aplicação deve ser conferida em cada endpoint e caso de uso; não representa uma auditoria concluída de todas as permissões.

| Informação ou recurso | Acesso previsto |
| --- | --- |
| Dados do próprio perfil | Titular autenticado, nos campos permitidos para consulta ou edição |
| Cadastros de usuários | Administração e gestão autorizada, conforme a necessidade e o escopo institucional |
| Dados de participantes de um TCC | Participantes vinculados e gestão autorizada, limitados às informações necessárias ao fluxo |
| Propostas e acompanhamento do TCC | Estudantes e orientadores envolvidos, além da gestão responsável pelas etapas correspondentes |
| Documentos acadêmicos e versão final | Usuários vinculados ao TCC e perfis de gestão ou biblioteca autorizados pelo fluxo |
| Avaliações e informações da banca | Avaliadores vinculados e participantes autorizados conforme a etapa e a regra acadêmica |
| Assinaturas | Signatários e usuários autorizados a acompanhar o documento |
| Senhas, códigos e tokens | Serviços responsáveis pela autenticação; não devem ser disponibilizados em consultas comuns |
| Logs e ferramentas administrativas | Equipe técnica autorizada, com acesso restrito ao ambiente |
| Informações institucionais públicas | Somente os dados disponibilizados explicitamente pelos endpoints públicos |

Os perfis existentes incluem administração, coordenação, supervisão, orientação, estudante, banca e biblioteca. Cada perfil deve receber apenas as permissões necessárias às suas atribuições.

### 3.2 Controles verificados e limites da análise

No fluxo de arquivos assinados e no download da versão final, o código verifica conta ativa e permite acesso por vínculo ao TCC, administração ou gestão/biblioteca no mesmo vínculo de campus e curso.

Os uploads de monografia e versão final possuem verificações de perfil e vínculo institucional.

Esses controles não demonstram que todos os endpoints têm a mesma proteção. A revisão deve abranger também consultas de usuários, filtros, avaliações, assinaturas e demais operações.

Existem consultas de usuários com autorização ampla e uma consulta por e-mail sem exigência de autenticação no controller. Os campos retornados, a necessidade dessas consultas e os controles contra enumeração devem ser revisados antes de afirmar que toda a matriz está implementada.

## 4. Modelagem resumida de ameaças

### 4.1 Ativos e fronteiras de confiança

Os principais ativos são contas, credenciais, dados pessoais, documentos, avaliações, assinaturas, banco de dados, armazenamento e artefatos de publicação.

O fluxo básico envolve:

**Navegador → interface/API → PostgreSQL, Garage e serviço de e-mail.**

A aplicação também envia registros técnicos à observabilidade. A esteira de CI/CD processa o código e publica artefatos.

Cada passagem entre esses componentes representa uma fronteira de confiança: informações recebidas precisam ser validadas, e o acesso deve ser autenticado e autorizado quando necessário.

### 4.2 Ameaças, impactos e tratamento

| Categoria STRIDE | Ameaça | Impacto | Controles e medidas de tratamento |
| --- | --- | --- | --- |
| Falsificação de identidade | Uso indevido de credenciais, tokens ou códigos de recuperação | Acesso à conta de outra pessoa | Validação de JWT, proteção da recuperação, códigos de uso único e rotação de credenciais |
| Adulteração | Alteração de documentos, avaliações ou recursos de outro usuário | Perda de integridade do processo acadêmico | Autorização na API, validação de entradas, verificações de vínculo e testes negativos |
| Repúdio | Dificuldade de identificar a origem de uma operação | Prejuízo à investigação de alterações | Registros de assinatura e eventos técnicos; avaliar cobertura e integridade da auditoria |
| Divulgação de informações | Exposição de dados em respostas, arquivos, logs ou erros | Violação de privacidade e acesso indevido | Minimização das respostas, autorização de arquivos, erros genéricos e revisão dos logs |
| Negação de serviço | Tentativas excessivas, arquivos grandes ou operações custosas | Indisponibilidade ou degradação | Limitação de requisições, limites de upload e conversão; complementar com controles de infraestrutura |
| Elevação de privilégio | Acesso com perfil ou escopo institucional inadequado | Execução de operações não autorizadas | Validação de perfis e escopo, revogação de sessões e revisão dos endpoints |

A modelagem deve ser revisada quando houver alterações de arquitetura, integrações, permissões, categorias de dados ou exposição dos serviços.

## 5. Controles mínimos adotados

| Área | Controles presentes no projeto |
| --- | --- |
| Autenticação | Hash de senhas com BCrypt e validação de assinatura, validade, emissor, destinatário e algoritmo dos JWTs |
| Sessões | Verificação da situação da conta e mecanismos de invalidação após alterações relevantes |
| Recuperação de senha | Comprovante protegido em cookie HttpOnly e consumo atômico dos códigos |
| Autorização | Restrições por perfil e verificações de vínculo nos fluxos documentados |
| Entradas | Validações de formato, conteúdo e regras de negócio no servidor |
| Uploads | Limite de 20 MiB nos fluxos de monografia e versão final, verificação preliminar de PDF e nomes definidos no servidor |
| Documentos HTML/PDF | Restrição de scripts no visualizador e bloqueio de recursos externos na conversão de PDF |
| Requisições públicas | Limitação de frequência nos endpoints sensíveis abrangidos pela política |
| Respostas da aplicação | Cabeçalhos defensivos, CORS configurado e tratamento de erros internos com mensagens públicas genéricas |
| Qualidade e segurança | Testes, cobertura, análise estática, verificação de dependências, busca de segredos e análise dinâmica na esteira |

Os detalhes técnicos e os testes relacionados estão no [catálogo de controles de segurança da aplicação](https://github.com/ifpebj-ti/gestao-tccs/blob/main/docs/security/tasks-seguranca-2026-11-11.md).

A proteção do ambiente depende também de HTTPS, redes, permissões, credenciais e configuração dos serviços. Aprovação no CI não comprova a ativação desses controles em produção.

## 6. Boas práticas de desenvolvimento seguro

### Autenticação e sessões

- Utilizar os mecanismos de autenticação existentes.
- Não armazenar senhas em texto puro.
- Não registrar senhas, códigos ou tokens em logs.
- Testar sessões expiradas, inválidas e revogadas.
- Não considerar cookies ou marcadores da interface como prova suficiente de autorização.

### Autorização

- Verificar permissões na API, mesmo quando a interface oculta uma ação.
- Validar o acesso ao recurso solicitado, além do perfil.
- Considerar curso, campus, vínculo e situação da conta.
- Testar tentativas de acesso a recursos de outros usuários.
- Evitar retornar entidades completas quando um DTO com menos campos for suficiente.

### Entradas e arquivos

- Validar dados no servidor.
- Utilizar consultas parametrizadas e os mecanismos seguros de persistência.
- Tratar conteúdo fornecido por usuários como não confiável.
- Aplicar limites antes de carregar arquivos integralmente em memória.
- Não confiar apenas na extensão ou no MIME.
- Não permitir que nomes enviados pelo usuário determinem caminhos de armazenamento.

### Dependências e esteira

- Revisar atualizações e compatibilidade entre bibliotecas.
- Analisar os resultados dos scanners.
- Documentar falsos positivos com exceções específicas.
- Não desativar verificações amplas para aprovar uma alteração.
- Vincular evidências ao commit efetivamente testado.

### Segredos, logs e erros

- Fornecer credenciais pela configuração do ambiente.
- Manter `.env` e arquivos privados fora do Git.
- Utilizar segredos exclusivos por ambiente.
- Substituir ou revogar credenciais expostas.
- Preferir identificadores técnicos nos logs.
- Não serializar documentos, corpos completos de requisição ou objetos com credenciais.
- Retornar mensagens públicas sem detalhes de infraestrutura.

Há registros de e-mail e de filtros de consulta em partes do código. A minimização dos logs ainda deve ser revisada; não se deve afirmar que todos os registros estão livres de dados pessoais.

## 7. Cuidados de privacidade

### 7.1 Coleta e utilização

A equipe deve justificar a necessidade de cada campo e limitar seu uso às finalidades acadêmicas e operacionais correspondentes.

Novos campos, relatórios e integrações precisam de revisão de privacidade antes da implementação. Dados coletados para gestão acadêmica não devem ser reutilizados automaticamente para divulgação, pesquisa ou outras finalidades.

A instituição responsável deve definir e registrar as bases legais aplicáveis. Este guia não presume que todo tratamento depende de consentimento.

### 7.2 Desenvolvimento, testes e apresentações

- Preferir dados sintéticos.
- Não copiar bancos ou documentos reais para máquinas pessoais e ambientes de CI.
- Não publicar dados reais em issues, PRs, screenshots ou vídeos.
- Revisar evidências antes de compartilhá-las.
- Quando houver necessidade de dados reais, exigir autorização e controles específicos.
- Não considerar a simples substituição do nome como anonimização suficiente.

### 7.3 Armazenamento e compartilhamento

O PostgreSQL mantém registros estruturados; o Garage armazena arquivos por API compatível com S3. O serviço de e-mail processa as informações necessárias aos envios, e a observabilidade recebe registros conforme a instrumentação.

Antes do uso com dados reais, devem ser verificadas as permissões dos buckets, a exposição das portas, as contas técnicas, as conexões protegidas e o acesso aos painéis.

Não há comprovação neste guia de criptografia em repouso ou de uma política de backups implantada.

### 7.4 Retenção, descarte e solicitações dos titulares

Prazos de retenção, descarte de documentos e tratamento de cópias de segurança precisam ser definidos pela instituição responsável, considerando as obrigações de guarda acadêmica.

O procedimento deve identificar as categorias de dados, a finalidade da conservação, os responsáveis e a forma de eliminação ou anonimização.

Também devem ser definidos o canal institucional de privacidade e o procedimento para receber e avaliar solicitações dos titulares. Este documento não afirma que existem funcionalidades automáticas para todas essas solicitações.

## 8. Responsabilidades

| Participante | Responsabilidade |
| --- | --- |
| Equipe de desenvolvimento | Implementar controles, testar permissões, corrigir falhas e manter a documentação |
| Revisores | Avaliar impactos de segurança e privacidade nas alterações |
| Responsáveis pelos ambientes | Configurar acessos, aplicar versões, gerenciar segredos, backups e serviços |
| Gestão institucional | Definir regras de acesso, finalidades, retenção e atendimento de privacidade |
| Usuários | Proteger credenciais, utilizar os acessos adequadamente e evitar envio desnecessário de dados |
| Responsáveis pela segurança | Acompanhar relatos, coordenar a triagem e registrar o tratamento dos incidentes |

Os responsáveis nominais e os canais institucionais precisam ser formalizados pela equipe e pela instituição antes da operação com dados reais.

## 9. Vulnerabilidades e incidentes

Possíveis vulnerabilidades devem ser comunicadas pelo [reporte privado do GitHub](https://github.com/ifpebj-ti/gestao-tccs/security/advisories/new), conforme a [Política de Segurança](https://github.com/ifpebj-ti/gestao-tccs/blob/main/SECURITY.md).

Não incluir credenciais ou dados reais no relato.

O tratamento deve contemplar:

1. Registrar a ocorrência e preservar evidências com acesso restrito.
2. Avaliar os componentes, ambientes e dados envolvidos.
3. Conter o problema, restringindo acessos ou revogando credenciais quando necessário.
4. Corrigir a causa e validar a solução.
5. Confirmar a aplicação da correção nos ambientes afetados.
6. Registrar o resultado e revisar os controles.

Incidentes com dados pessoais devem ser encaminhados aos responsáveis institucionais para avaliação das providências e comunicações cabíveis. O canal de vulnerabilidades não substitui o atendimento institucional de privacidade.

## 10. Limitações e prioridades

| Tema | Situação ou necessidade de verificação |
| --- | --- |
| Autorização | Expandir a revisão de escopo e minimização a todos os endpoints |
| Sessões no navegador | Há tokens acessíveis a JavaScript; avaliar evolução para sessão HttpOnly/BFF |
| XSS e CSP | A política inicial não equivale a uma CSP completa com nonce |
| Arquivos PDF | Verificações preliminares não substituem parser, antivírus ou CDR |
| Enumeração de contas | Revisar diferenças de resposta e consultas públicas |
| Limitação de requisições | O controle por IP e instância precisa de avaliação para proxy e múltiplas réplicas |
| Logs | Revisar dados pessoais, retenção, permissões e redação de informações |
| Infraestrutura | Comprovar HTTPS, proxy, isolamento de serviços e proteção dos painéis no ambiente implantado |
| Credenciais | Confirmar a rotação nos ambientes que utilizaram valores antigos |
| Privacidade institucional | Formalizar responsáveis, bases legais, canal de atendimento, retenção e descarte |
| Backups e recuperação | Definir a política e comprovar restauração e proteção das cópias |

A conclusão de uma tarefa documental não encerra essas medidas técnicas ou institucionais.

## 11. Revisão e evidências

O guia deve ser revisado quando houver alteração relevante de dados, permissões, integrações, infraestrutura ou controles.

Cada revisão deve registrar data, commit ou versão analisada, responsável pela revisão e pendências identificadas.

Resultados de testes e scanners devem ser consultados na execução correspondente. A cobertura e as quantidades de testes de uma execução histórica não devem ser apresentadas como resultados permanentes.

## 12. Referências

- [Política de Segurança](https://github.com/ifpebj-ti/gestao-tccs/blob/main/SECURITY.md)
- [Guia de Contribuição](https://github.com/ifpebj-ti/gestao-tccs/blob/main/CONTRIBUTING.md)
- [Controles de segurança da aplicação](https://github.com/ifpebj-ti/gestao-tccs/blob/main/docs/security/tasks-seguranca-2026-11-11.md)
- [Segurança da esteira e infraestrutura](https://github.com/ifpebj-ti/gestao-tccs/blob/main/docs/security/ci-cd-auditoria.md)
- [Lei Geral de Proteção de Dados Pessoais — texto atualizado](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html)