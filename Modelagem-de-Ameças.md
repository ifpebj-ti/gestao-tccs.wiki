# Modelagem de Ameaças

## 1. Objetivo

Esta modelagem identifica os ativos, os fluxos de dados, as fronteiras de confiança e as ameaças relevantes para o GradusFlow, relacionando os possíveis impactos às medidas de proteção existentes e necessárias.

O documento orienta decisões de desenvolvimento, revisão de segurança, testes e operação. Seu objetivo é apoiar a redução dos riscos à confidencialidade, integridade, disponibilidade e rastreabilidade das informações.

A análise utiliza um Diagrama de Fluxo de Dados (DFD), as categorias STRIDE e uma priorização qualitativa dos cenários.

| Informação | Referência |
| --- | --- |
| Sistema | GradusFlow — Sistema de Gestão de TCCs |
| Revisão | 3.0 |
| Última revisão | 15/11/2026 |
| Versão de referência | 2.14.0 |

## 2. Escopo e premissas

O GradusFlow apoia o gerenciamento de propostas, orientações, bancas, avaliações, documentos e assinaturas relacionados aos Trabalhos de Conclusão de Curso.

Esta modelagem contempla:

- Acesso pelo navegador e interação com o frontend.
- Autenticação, recuperação de acesso e gerenciamento de sessões.
- Autorização das operações e acesso aos recursos.
- Persistência de dados acadêmicos e cadastrais.
- Upload, download, armazenamento e processamento de documentos.
- Recebimento de PDFs assinados.
- Notificações e tarefas em segundo plano.
- Logs, métricas e interfaces administrativas.
- Dependências, construção e publicação de imagens.

### 2.1 Premissas de segurança

- O navegador é um ambiente não confiável.
- Identificadores, arquivos e informações de perfil enviados pelo cliente devem ser validados pelo servidor.
- Ocultar uma funcionalidade na interface não constitui controle de autorização.
- A autenticação não concede acesso automático a todos os recursos.
- As permissões devem considerar papel, vínculo acadêmico, curso, campus, participação no TCC e estado do processo.
- Credenciais devem ser específicas de cada ambiente e mantidas fora do código versionado.
- Serviços internos devem possuir exposição e permissões limitadas às necessidades da aplicação.
- Testes de segurança devem ocorrer em ambientes autorizados, com dados fictícios ou devidamente protegidos.

### 2.2 Limitações da análise

Uma ameaça representa um cenário de risco, não necessariamente uma vulnerabilidade explorada.

A existência de testes, scanners ou controles não comprova proteção integral. Da mesma forma, a ausência de alertas conhecidos não demonstra inexistência de falhas.

Os controles de infraestrutura devem ser verificados no ambiente efetivamente implantado. A análise da aplicação não comprova, isoladamente, configuração segura de rede, certificados, permissões de nuvem ou recuperação de desastres.

## 3. Visão geral da arquitetura

| Componente | Responsabilidade |
| --- | --- |
| Frontend | Interface em Next.js, React e TypeScript para interação com os processos acadêmicos e consumo da API. |
| API | Backend ASP.NET Core/.NET responsável pela autenticação, autorização e execução das regras de negócio. |
| Banco de dados | PostgreSQL para persistência de cadastros, vínculos acadêmicos, avaliações e estados dos processos. |
| Armazenamento de objetos | Garage, com API compatível com S3, para armazenamento dos documentos gerenciados pela aplicação. |
| Processamento de documentos | Geração, conversão e leitura de PDFs utilizados nos fluxos acadêmicos. |
| Assinatura externa | O usuário utiliza o portal Gov.br e retorna ao sistema com o PDF assinado. |
| Agenda | Disponibilização de arquivos ICS e links para serviços de calendário. |
| Notificações | Envio de mensagens por SMTP. |
| Tarefas em segundo plano | Processamento de atividades por meio do Hangfire. |
| Observabilidade | Coleta de logs, métricas e traces para acompanhamento da aplicação. |
| Desenvolvimento e publicação | Repositório GitHub, GitHub Actions e imagens disponibilizadas no GHCR. |

A assinatura realizada fora da aplicação deve ser tratada como uma interação com um serviço externo. O recebimento de um arquivo enviado pelo usuário não comprova, por si só, a autenticidade de seu conteúdo ou de suas assinaturas.

Os perfis funcionais incluem discente, docente/orientador, banca, coordenação, supervisão, biblioteca e administração, além dos participantes externos previstos pelos fluxos.

## 4. Ativos e requisitos de proteção

| ID | Ativo | Requisitos principais | Impacto de comprometimento |
| --- | --- | --- | --- |
| AST-01 | Dados cadastrais, contatos e vínculos acadêmicos | Confidencialidade, integridade e minimização | Exposição de dados pessoais, fraude ou acesso fora do escopo autorizado. |
| AST-02 | Propostas, monografias e anexos | Controle de acesso, integridade e disponibilidade | Divulgação indevida, substituição ou perda de produção acadêmica. |
| AST-03 | Avaliações, atas, decisões e estados dos processos | Autorização, integridade e rastreabilidade | Alteração indevida de resultados e comprometimento do processo acadêmico. |
| AST-04 | Documentos assinados e identificação dos signatários | Integridade, autenticidade e evidências de validação | Associação incorreta de autoria ou aceitação de documento inadequado. |
| AST-05 | Senhas, tokens, códigos, cookies e credenciais de serviços | Sigilo, expiração e rotação | Apropriação de contas, falsificação de sessões ou acesso a serviços internos. |
| AST-06 | Logs, traces e registros de ações | Integridade, acesso restrito e retenção adequada | Exposição de informações ou dificuldade de investigar incidentes. |
| AST-07 | Código, dependências, imagens e automação | Origem verificável, integridade e revisão | Distribuição de componentes adulterados ou vulneráveis. |
| AST-08 | Banco, armazenamento e recursos computacionais | Disponibilidade, capacidade e recuperação | Indisponibilidade e perda de informações. |
| AST-09 | Configurações e interfaces administrativas | Mínimo privilégio e acesso restrito | Alteração de controles ou comprometimento da operação. |

A classificação dos dados deve considerar seu conteúdo, finalidade e contexto. Nem todo dado pessoal é automaticamente classificado como dado pessoal sensível.

## 5. Fluxos de dados

```mermaid
flowchart TB
    subgraph TB01["TB-01 — Cliente"]
        U["Usuários e participantes externos"]
        FE["Frontend"]
        U -->|"F1: navegação e formulários"| FE
    end

    subgraph TB02["TB-02 — Aplicação"]
        API["API: autenticação, autorização e regras"]
        PDF["Processamento de PDFs"]
        JOB["Tarefas em segundo plano"]
        API -->|"F5: geração e leitura de documentos"| PDF
        API -->|"F6: agendamento de tarefas"| JOB
    end

    subgraph TB03["TB-03 — Persistência"]
        DB[("PostgreSQL")]
        S3[("Garage / S3")]
    end

    subgraph TB04["TB-04 — Serviços externos"]
        GOV["Portal de assinatura Gov.br"]
        MAIL["Servidor SMTP"]
        CAL["Calendário externo / ICS"]
    end

    subgraph TB05["TB-05 — Administração e observabilidade"]
        OBS["Logs, métricas, traces e painéis"]
    end

    subgraph TB06["TB-06 — Desenvolvimento e publicação"]
        GH["Repositório, revisão e automação"]
        REG["Registro de imagens"]
        GH -->|"F10: construção e publicação"| REG
    end

    FE -->|"F2: requisições, sessão e arquivos"| API
    API -->|"F3: consultas e alterações"| DB
    API -->|"F4: armazenamento e recuperação de objetos"| S3
    JOB -->|"F6: persistência de tarefas"| DB

    U -->|"F7: assinatura externa"| GOV
    GOV -->|"F7: documento devolvido ao usuário"| U

    FE -->|"F8: link ou arquivo de agenda"| CAL
    API -->|"F9: códigos e notificações"| MAIL
    JOB -->|"F9: notificações"| MAIL

    API -.->|"F11: telemetria"| OBS
    REG -.->|"F12: distribuição para execução"| API
```

O diagrama representa relações lógicas. Não demonstra, por si só, isolamento de rede, criptografia ou configuração segura da infraestrutura.

### 5.1 Descrição dos fluxos

| Fluxo | Dados ou operação | Proteção necessária |
| --- | --- | --- |
| F1 | Formulários, navegação e apresentação de conteúdo | Validação de entrada e renderização segura. |
| F2 | Requisições à API, sessão e arquivos | Transporte protegido, autenticação e autorização no servidor. |
| F3 | Dados cadastrais e acadêmicos | Consultas seguras, mínimo privilégio e integridade dos vínculos. |
| F4 | Documentos e referências de objetos | Autorização por objeto e restrição de acesso ao armazenamento. |
| F5 | Conteúdo processado como PDF | Limites de tamanho, isolamento e validação de arquivos. |
| F6 | Tarefas e estados de execução | Controle de acesso, integridade e tratamento de falhas. |
| F7 | Documento enviado ao serviço externo e devolvido pelo usuário | Validação de integridade e assinatura no recebimento. |
| F8 | Informações de agenda | Minimização dos dados compartilhados. |
| F9 | Códigos e notificações | Expiração, proteção de credenciais e prevenção de abuso. |
| F10 | Código, dependências e imagens | Revisão, análise de segurança e integridade da publicação. |
| F11 | Eventos e informações operacionais | Redução de dados pessoais e exclusão de credenciais dos registros. |
| F12 | Imagens utilizadas na execução | Conferência de origem, versão e digest. |

## 6. Fronteiras de confiança

| Fronteira | Mudança de confiança | Requisitos |
| --- | --- | --- |
| Cliente → Aplicação | Dados controlados pelo usuário entram no servidor | Validar formato, identidade, permissão e vínculo com o recurso. |
| Aplicação → Persistência | A aplicação utiliza credenciais de serviços | Restringir permissões, proteger credenciais e controlar objetos. |
| Aplicação/cliente → Serviços externos | Dados deixam o domínio da aplicação ou retornam de terceiros | Minimizar compartilhamento e validar os retornos. |
| Aplicação → Observabilidade | Informações de execução tornam-se registros persistidos | Controlar conteúdo, acesso, integridade e retenção. |
| Desenvolvimento → Publicação | Alterações tornam-se componentes executáveis | Revisar mudanças, validar dependências e verificar os artefatos. |
| Administração → Serviços internos | Operadores acessam configurações e recursos privilegiados | Aplicar autenticação, mínimo privilégio e rastreabilidade. |

A autorização deve ser reavaliada quando uma operação atravessa uma fronteira. Uma identidade válida em um componente não deve ser automaticamente considerada autorizada em outro.

## 7. Classificação STRIDE

| Categoria | Descrição | Propriedade relacionada |
| --- | --- | --- |
| S — Spoofing | Falsificação de identidade de usuário ou serviço | Autenticidade |
| T — Tampering | Alteração não autorizada de dados ou componentes | Integridade |
| R — Repudiation | Contestação de uma ação sem evidência suficiente | Rastreabilidade |
| I — Information Disclosure | Divulgação de informações a quem não deveria acessá-las | Confidencialidade |
| D — Denial of Service | Interrupção ou degradação da disponibilidade | Disponibilidade |
| E — Elevation of Privilege | Execução de ações além das permissões concedidas | Autorização |

## 8. Registro de ameaças

### 8.1 Falsificação de identidade

| ID | Cenário | Ativos | Impacto | Controles e tratamento |
| --- | --- | --- | --- | --- |
| S-01 | Usuário envia identificador de outra pessoa em uma operação de assinatura | AST-03, AST-04 | Associação indevida de autoria | Comparar a identidade autenticada com o usuário informado e verificar sua participação no documento e no processo. A comparação existe no fluxo analisado; manter testes negativos por papel e vínculo. |
| S-02 | PDF apresenta assinatura sem validação suficiente de integridade, confiança ou identidade | AST-04 | Aceitação de documento inadequado | A implementação verifica características do arquivo e presença de assinatura. É necessário definir e validar os requisitos criptográficos e institucionais aplicáveis. |
| S-03 | Token forjado, chave comprometida ou sessão mantém permissões antigas | AST-05 | Apropriação de conta ou acesso indevido | Validar assinatura, algoritmo, expiração, emissor, destinatário e estado da conta. Rejeitar configurações inseguras, proteger chaves e manter rotação e revogação. |
| S-04 | Código ou comprovante de recuperação é falsificado ou reutilizado | AST-05 | Troca indevida de senha | Utilizar expiração, consumo único e comprovante protegido. Verificar concorrência, repetição e configuração dos cookies no ambiente utilizado. |

### 8.2 Adulteração

| ID | Cenário | Ativos | Impacto | Controles e tratamento |
| --- | --- | --- | --- | --- |
| T-01 | Documento é substituído ou associado a um objeto incorreto | AST-02, AST-04 | Perda de integridade e associação indevida | Autorizar a operação por objeto, gerar identificadores no servidor e validar vínculos. Definir integridade, recuperação e substituição legítima dos arquivos. |
| T-02 | Tráfego entre componentes é interceptado ou alterado | AST-01, AST-02, AST-05 | Exposição ou modificação de informações | Configurar transporte protegido conforme o ambiente e restringir a rede dos serviços. A configuração precisa ser verificada na implantação. |
| T-03 | Conversão de documentos tenta acessar rede ou arquivos locais | AST-05, AST-08 | SSRF, leitura indevida e consumo de recursos | O conversor analisado utiliza recuperação offline de recursos e limites de entrada. Manter testes e revisar outros consumidores de URLs e arquivos. |

### 8.3 Repúdio

| ID | Cenário | Ativos | Impacto | Controles e tratamento |
| --- | --- | --- | --- | --- |
| R-01 | Usuário contesta autoria, conteúdo ou momento de uma assinatura | AST-03, AST-04, AST-06 | Dificuldade de comprovar e reconstruir o ato | Definir evidências necessárias de identidade, conteúdo, versão e instante. Registros operacionais não comprovam, isoladamente, trilha imutável ou validação jurídica. |
| R-02 | Ações relevantes não possuem registros suficientes ou os registros podem ser alterados | AST-06 | Investigação incompleta | Definir eventos de auditoria, acesso, integridade e retenção. Evitar coleta excessiva de dados pessoais. |

### 8.4 Divulgação de informações

| ID | Cenário | Ativos | Impacto | Controles e tratamento |
| --- | --- | --- | --- | --- |
| I-01 | Consulta por e-mail permite identificar contas ou obter dados cadastrais | AST-01 | Enumeração e exposição de dados pessoais | A análise estática identifica uma consulta sem autenticação no método e com retorno de dados pessoais. Confirmar seu alcance e restringir a resposta conforme a finalidade, preservando os fluxos legítimos de acesso. |
| I-02 | Usuário autenticado consulta cadastro de outra pessoa sem autorização por objeto | AST-01 | Exposição fora da necessidade de acesso | A autenticação existe, mas o caminho examinado exige revisão da autorização por solicitante e recurso. Definir autoacesso e exceções por papel ou vínculo. |
| I-03 | Banco, armazenamento ou painéis administrativos ficam expostos | AST-05, AST-06, AST-08, AST-09 | Acesso privilegiado indevido | Restringir portas, redes e interfaces; exigir autenticação e mínimo privilégio. Verificar a exposição em cada ambiente. |
| I-04 | Script malicioso acessa sessão ou dados no navegador | AST-01, AST-05 | Roubo de sessão e informações | Existem headers defensivos e CSP inicial. A sessão acessível a JavaScript mantém risco em caso de execução de script; avaliar CSP e estratégia de armazenamento da sessão. |
| I-05 | Logs, erros ou notificações incluem informações além do necessário | AST-01, AST-05, AST-06 | Divulgação por canais secundários | Remover credenciais e conteúdo privado, reduzir identificadores e revisar mensagens e permissões de leitura. |

### 8.5 Negação de serviço

| ID | Cenário | Ativos | Impacto | Controles e tratamento |
| --- | --- | --- | --- | --- |
| D-01 | Tentativas repetidas de autenticação ou envio de códigos consomem recursos | AST-05, AST-08 | Força bruta, abuso de e-mail e degradação | Existe limitação pública por IP. Avaliar limites por conta, envio de mensagens, proxies confiáveis e coordenação entre instâncias. |
| D-02 | Arquivo grande ou malformado sobrecarrega memória, CPU ou armazenamento | AST-02, AST-08 | Indisponibilidade | Existem validações em uploads, mas os fluxos possuem diferenças. Aplicar limites antes da leitura integral, controlar concorrência e tratar falhas dos parsers. |
| D-03 | Falha de banco ou armazenamento impede a continuidade dos processos | AST-02, AST-03, AST-08 | Interrupção e possível perda de dados | Definir backup, restauração, monitoramento e procedimentos de recuperação; comprovar sua operação com testes. |

### 8.6 Elevação de privilégio

| ID | Cenário | Ativos | Impacto | Controles e tratamento |
| --- | --- | --- | --- | --- |
| E-01 | Perfil válido acessa TCC, documento ou ação fora de seu curso, campus ou participação | AST-01, AST-02, AST-03 | Acesso ou alteração indevidos | Verificar papel, vínculo e estado do processo em cada operação. Os controles presentes em alguns fluxos não comprovam cobertura integral da API. |
| E-02 | Componente comprometido ou alteração inadequada chega à publicação | AST-07 | Execução de código adulterado | Manter revisão, validações de segurança, permissões mínimas e conferência de origem e integridade das imagens. |
| E-03 | Credencial de serviço possui privilégios superiores aos necessários | AST-05, AST-08, AST-09 | Ampliação do impacto de um comprometimento | Separar credenciais por ambiente e função, limitar permissões e revisar acessos administrativos. |

## 9. Priorização dos riscos

A priorização considera:

- Impacto sobre os ativos e processos acadêmicos.
- Necessidade de autenticação ou privilégio para executar o cenário.
- Facilidade de descoberta e repetição.
- Quantidade de usuários e recursos potencialmente afetados.
- Controles existentes e incertezas de validação.

As prioridades são qualitativas e orientam a ordem de investigação e tratamento. Não representam exploração comprovada nem classificação CVSS.

| Prioridade | Cenários | Justificativa |
| --- | --- | --- |
| Alta | Consultas cadastrais e autorização por objeto: I-01, I-02 e E-01 | Podem permitir acesso a informações ou ações fora do escopo permitido. Exigem análise dos contratos e testes com identidades distintas. |
| Alta | Validação de assinatura e evidência do ato: S-02 e R-01 | Afetam documentos e decisões acadêmicas; dependem de requisitos de integridade e identidade claramente definidos. |
| Alta | Sessões, recuperação e credenciais: S-03, S-04 e E-03 | Um comprometimento pode permitir apropriação de conta ou ampliação de acesso. |
| Alta | Uploads e processamento: D-02 e T-03 | Entradas controladas pelo usuário podem afetar recursos e serviços internos. |
| Dependente da exposição | Transporte, serviços internos e recuperação: T-02, I-03 e D-03 | A prioridade efetiva depende das configurações e da acessibilidade do ambiente implantado. |
| Contínua | Logs, cadeia de publicação e abuso de requisições: R-02, I-05, E-02 e D-01 | Necessitam manutenção, acompanhamento e revisão recorrentes. |

A prioridade deve ser reavaliada após a reprodução dos cenários, mudanças de arquitetura ou implantação de novos controles.

## 10. Situação dos controles

| Área | Situação observada | Limitação ou verificação necessária |
| --- | --- | --- |
| Autenticação JWT | Validações de token e estado da conta presentes | Manter proteção das chaves e verificar configuração por ambiente. |
| Recuperação de acesso | Expiração, comprovante protegido e consumo único presentes | Validar cookies, concorrência e operação entre instâncias. |
| Autorização | Verificações presentes em determinados fluxos | Completar revisão por endpoint, objeto, papel e vínculo. |
| Uploads | Limites e validações presentes | Uniformizar proteção antes da leitura em todos os fluxos. |
| Assinaturas | Verificação de características e presença de assinatura | Definir validação criptográfica e critérios institucionais. |
| Conversão de PDFs | Restrição de recursos externos no conversor analisado | Manter regressões e revisar outros pontos de processamento. |
| Navegador | Headers defensivos e CSP inicial | Avaliar política de scripts e proteção da sessão. |
| Limitação de requisições | Limiter público por IP | Avaliar abuso distribuído, por conta e entre instâncias. |
| Publicação | Revisão, scanners e verificações de artefatos | Manter permissões e triagem de achados. |
| Infraestrutura | Configurações dependentes do ambiente | Validar rede, TLS, acesso administrativo e recuperação após implantação. |

“Controle presente” descreve o alcance observado. Não equivale a risco eliminado ou validação completa de todos os fluxos.

## 11. Verificação dos controles

A validação deve combinar revisão de código, testes automatizados e verificações no ambiente autorizado.

| Área | Verificações esperadas |
| --- | --- |
| Autenticação | Recusar tokens inválidos, expirados, com algoritmo não permitido ou de conta sem acesso válido. |
| Recuperação | Recusar comprovantes ausentes, códigos expirados e reutilização; verificar consumo concorrente. |
| Autorização | Testar acesso próprio, acesso permitido e acesso negado entre usuários, cursos, campi e participantes distintos. |
| Documentos | Recusar associação e download sem permissão; verificar substituições e vínculos. |
| Uploads | Recusar excesso de tamanho antes da leitura integral e tratar arquivos malformados. |
| Assinaturas | Testar integridade do documento, confiança e identidade conforme a política definida. |
| Processamento | Impedir acesso indevido a rede e arquivos locais. |
| Navegador | Verificar renderização segura, política de scripts e comportamento da sessão. |
| Logs | Confirmar ausência de credenciais e conteúdo privado e verificar permissões de acesso. |
| Infraestrutura | Inspecionar exposição, transporte e permissões; testar restauração. |
| Publicação | Verificar origem, integridade e resultados das análises dos componentes distribuídos. |

Testes de caminhos positivos devem ser acompanhados de casos negativos. Cobertura de código e resultados de scanners são evidências complementares, não substitutos da análise de autorização e das regras de negócio.

## 12. Plano de tratamento

| Ação | Resultado esperado | Critério de conclusão |
| --- | --- | --- |
| Revisar consultas cadastrais | Redução de exposição e enumeração | Contratos mínimos e testes de acesso compatíveis com os fluxos legítimos. |
| Consolidar matriz de autorização | Permissões verificadas por operação e objeto | Casos positivos e negativos documentados e automatizados quando aplicável. |
| Definir política de assinatura | Critérios claros de aceitação de documentos assinados | Requisitos aprovados pelos responsáveis e validações correspondentes testadas. |
| Uniformizar processamento de arquivos | Redução de abuso de recursos | Limites antecipados e tratamento de falhas em todos os fluxos relevantes. |
| Revisar sessão e CSP | Redução do impacto de scripts indevidos | Política compatível com a aplicação e fluxos funcionais preservados. |
| Revisar registros e retenção | Rastreabilidade com minimização de dados | Eventos, acesso e prazos definidos, sem exposição desnecessária. |
| Validar infraestrutura | Serviços com exposição e privilégios adequados | Evidências do ambiente implantado e recuperação testada. |
| Manter gestão de componentes | Redução de riscos da cadeia de software | Atualizações avaliadas, achados tratados e integridade dos artefatos verificada. |

Os responsáveis, prazos e registros de execução devem ser acompanhados no planejamento do projeto. Esta página mantém a visão técnica dos riscos, sem substituir o controle operacional das atividades.

## 13. Dados pessoais e responsabilidades

O tratamento de dados deve observar finalidade, necessidade de acesso, retenção e compartilhamento adequados ao processo institucional.

As medidas desta modelagem apoiam a proteção técnica das informações. Elas não constituem declaração de conformidade integral com a LGPD nem garantia de validade jurídica das assinaturas.

Decisões sobre retenção, aceitação de assinaturas, responsabilidades e resposta a incidentes devem envolver os responsáveis institucionais.

## 14. Manutenção

A modelagem deve ser revisada quando ocorrer:

- Inclusão de perfil, endpoint ou integração.
- Alteração de autenticação, autorização ou sessão.
- Mudança no armazenamento ou processamento de documentos.
- Implantação ou alteração da infraestrutura.
- Incidente ou achado relevante.
- Migração de componente que modifique fluxos ou controles.

Cada revisão deve atualizar a arquitetura, os cenários, as prioridades e a situação dos controles. Uma mitigação não deve ser considerada válida para versões posteriores sem verificar se suas premissas continuam aplicáveis.

## 15. Referências

- [OWASP — Threat Modeling](https://owasp.org/www-community/Threat_Modeling).
- [Microsoft — Categorias STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).
- [OWASP API Security — Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/).
- [Política de Segurança do GradusFlow](https://github.com/ifpebj-ti/gestao-tccs/security/policy).