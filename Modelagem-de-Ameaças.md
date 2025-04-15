## 1. Introdução
A modelagem de ameaças é uma etapa fundamental no desenvolvimento seguro de sistemas, permitindo identificar, analisar e mitigar possíveis vulnerabilidades desde as fases iniciais do projeto. Neste documento, foi aplicada a metodologia STRIDE, desenvolvida pela Microsoft, que classifica as ameaças em seis categorias: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service e Elevation of Privilege. Utilizando a ferramenta Threat Dragon, foi criado um modelo visual do sistema "Gestão de TCCs", no qual cada componente (atores, processos, fluxos de dados e armazenamentos) foi analisado individualmente quanto às ameaças que pode sofrer, com a proposta de cenários e mitigações adequadas para cada caso.

## 2. Diagrama de Modelagem de Ameaças
A seguir, apresenta-se o diagrama de modelagem de ameaças elaborado na ferramenta Threat Dragon.
![modelo_ameacas_gestao_tccs](https://github.com/user-attachments/assets/1e467d6b-3345-41a3-bf60-b2ddcc923162)

## 3. Identificação dos componentes do sistema
A modelagem de ameaças do sistema "Gestão de TCCs" inicia-se com a identificação dos principais componentes que compõem sua arquitetura. Os elementos foram organizados de forma a representar os papéis e as interações mais relevantes para o funcionamento e a segurança da aplicação:

* Usuário: Representa todos os perfis de acesso ao sistema (alunos, orientadores, membros da banca, coordenadores, secretaria), unificados como um único ator externo responsável por interagir com a interface principal da plataforma.
* Frontend Web: Camada de apresentação do sistema, acessada via navegador, responsável por exibir informações, coletar dados e interagir com o backend por meio de requisições HTTP.
* Backend API: Núcleo da lógica de negócio da aplicação. Recebe requisições do frontend, processa dados, acessa o banco de dados e se comunica com APIs externas.
* API Google Drive: Serviço externo utilizado para armazenar e gerenciar documentos vinculados ao TCC, como propostas, atas e avaliações.
* API Google Calendar: Serviço de agenda utilizado para criar eventos de defesa de TCC e enviar convites aos participantes, integrando datas, horários e links de videoconferência.
* API SouGov: Interface utilizada para a assinatura digital de documentos, garantindo autenticidade e validade jurídica ao processo.
* Banco de Dados PostgreSQL: Componente responsável pelo armazenamento persistente de dados do sistema, incluindo informações de usuários, informações de TCCs, informações de documentos, logs e permissões de acesso.

## 4. Análise de Ameaças (STRIDE)
### 4.1. S – Spoofing (Falsificação de Identidade)
Ocorre quando um agente malicioso se passa por outro usuário ou sistema, geralmente para obter acesso não autorizado.
| Ameaça | Componente Impactado | Mitigação |
|-------------|-------------|-------------|
| Acesso de usuário não autorizado     | Usuários (Ator)      | Tokens de primeiro acesso com validade curta, bloqueio após tentativas incorretas      |
| Uso de sessão roubada    | Frontend Web (Processo)      | Tokens curtos com expiração      |
| Acesso à API com token inválido ou forjado| Backend API (Processo) | Assinatura forte dos tokens, validação com expiração |

***

### 4.2. T – Tampering (Manipulação de Dados)
Envolve a modificação não autorizada de dados em trânsito ou em repouso.
| Ameaça | Componente Impactado | Mitigação |
|-------------|-------------|-------------|
| Manipulação do JavaScript | Frontend Web (Processo) | Aplicação de estratégias com Content Security Policy (CSP) |
| Manipulação de parâmetros na API | Backend API (Processo) | Controle de acesso baseado em contexto no backend |
| Modificação de requisição | Request (Fluxo de Dados) | Uso de HTTPS com TLS, validação de dados no backend |
| Vazamento de dados na resposta | Response (Fluxo de Dados) | Minimização de dados em resposta, mascaramento de informações sensíveis |
| Manipulação de resposta do backend | Response (Fluxo de Dados) | HTTPS end-to-end, validação de integridade no frontend |
| Alteração maliciosa em arquivos no Google Drive | Response (Fluxo de Dados) | Controle de permissões no Drive, versionamento de documentos |
| Alteração do payload antes da assinatura | Envio de documentos para assinar (Fluxo de Dados) | Verificação pós assinatura |
| Alteração de detalhes de evento | Agendamento de defesa do TCC (Fluxo de Dados) | Notificar usuários responsáveis sobre mudanças em eventos |
| Injeção ou modificação direta no banco | Queries de leitura e escrita de dados (Fluxo de Dados) | Validação de entrada |

***

### 4.3. R – Repudiation (Repúdio)
Refere-se à capacidade de um usuário negar que realizou determinada ação, caso o sistema não registre adequadamente logs ou evidências. Isso compromete a rastreabilidade e a responsabilização.
| Ameaça | Componente Impactado | Mitigação |
|-------------|-------------|-------------|
| Negação de ações realizadas | Usuários (Ator) | Registro de logs imutáveis com IP, timestamp e id do usuário, notificações por e-mail confirmando ações importantes |
| Falta de rastreabilidade das requisições | Backend API (Processo) | Logging detalhado com ID do usuário, IP e ação |
| Usuário nega que alterou dados | Banco de Dados PostgreSQL (Armazenamento) | Logging com quem fez a alteração, e quando |

***

### 4.4. I – Information Disclosure (Divulgação de Informações)
Envolve o vazamento ou exposição de informações sensíveis para partes não autorizadas.
| Ameaça | Componente Impactado | Mitigação |
|-------------|-------------|-------------|
| Vazamento por má configuração | Banco de Dados PostgreSQL (Armazenamento) | Acesso apenas por rede privada, roles com mínimo privilégio |
| Senhas visíveis no banco | Banco de Dados PostgreSQL (Armazenamento) | Hashing com salt nas senhas |
| Vazamento de informações nos parâmetros da URL | Request (Fluxo de Dados) | HTTPS, não usar GET para dados sensíveis |

***

### 4.5. D – Denial of Service (Negação de Serviço)
São ações que impedem o uso legítimo do sistema, geralmente por sobrecarga ou exploração de falhas. Isso pode tornar a aplicação indisponível para usuários legítimos.
| Ameaça | Componente Impactado | Mitigação |
|-------------|-------------|-------------|
| Consulta pesada sem índice ou com injeção | Banco de Dados PostgreSQL (Armazenamento) | Limitação de tempo de execução, monitoração e otimização de queries |
| Ataque DDoS via requisições maliciosas | Request (Fluxo de Dados) | Validação e sanitização de entrada, limitação de taxa (rate limiting) |
| Upload massivo ou acesso abusivo ao Drive | Upload/Download de arquivos (Fluxo de Dados) | Limites de tamanho, quotas de upload |
| Chamada excessiva à API de assinatura | Envio de documentos para assinar (Fluxo de Dados) | Limitação de requisições. |

***

### 4.6. E – Elevation of Privilege (Elevação de Privilégio)
Acontece quando um usuário comum obtém permissões mais elevadas do que deveria, conseguindo acessar ou controlar partes do sistema sem autorização adequada.
| Ameaça | Componente Impactado | Mitigação |
|-------------|-------------|-------------|
| Alterar dados do DOM para acessar funções | Frontend Web (Processo) | Autorização sempre feita no backend, nunca confiar no DOM |

***

Para ter acesso ao download do relatório completo, gerado pela ferramenta Threat Dragon, [clique aqui](https://github.com/user-attachments/files/19758696/modelo_ameacas_gestao_tccs.pdf).

Para ter acesso ao download do arquivo base (.json) do diagrama de modelagem de ameaças, [clique aqui](https://github.com/user-attachments/files/19758700/modelo_ameacas_gestao_tccs.json).

## 5. Conclusão
A modelagem de ameaças realizada com base na metodologia STRIDE permitiu uma análise aprofundada dos riscos de segurança associados ao sistema "Gestão de TCCs", ainda na fase de concepção. A identificação e categorização de ameaças específicas para cada componente — incluindo usuários, processos internos, integrações externas e armazenamento — possibilita a adoção de medidas preventivas eficazes desde as etapas iniciais do desenvolvimento.

Essa abordagem contribui significativamente para a construção de um sistema mais robusto, confiável e resiliente a ataques, ao mesmo tempo em que promove uma cultura de segurança proativa. Com os cenários e mitigações mapeados, a equipe de desenvolvimento poderá priorizar mecanismos de defesa adequados, garantindo a proteção de dados sensíveis e a continuidade dos serviços oferecidos pela plataforma.