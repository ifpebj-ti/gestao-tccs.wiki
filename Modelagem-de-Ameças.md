# Modelagem de Ameaças — GradusFlow

| Informação | Referência |
| --- | --- |
| Revisão | 3.0 |
| Data | 15/11/2026 |
| Base analisada | Release 2.14.0 |
| Commit de referência | `e18544f81c815925d9c42027806eed73b80cfbce` |
| Métodos | Diagrama de fluxo de dados, STRIDE e priorização DREAD |

## 1. Objetivo e escopo

Esta modelagem identifica os ativos do GradusFlow, as ameaças associadas aos seus fluxos, os possíveis impactos e as medidas de mitigação existentes ou necessárias.

O escopo inclui:

- Navegador e frontend.
- API e regras de autorização.
- Banco de dados.
- Armazenamento de documentos.
- Recuperação de acesso e gerenciamento de sessões.
- Processamento e recebimento de PDFs assinados.
- Notificações, tarefas em segundo plano e observabilidade.
- Dependências, imagens e pipeline de publicação.

O documento consolida a análise de ameaças do projeto em uma única página. As descrições de controles foram relacionadas à implementação de referência, distinguindo proteção implementada, proteção parcial e pendências.

Uma ameaça representa um cenário de risco. Sua inclusão nesta página não significa que tenha ocorrido um incidente ou que a exploração tenha sido demonstrada.

### 1.1 Premissas e limitações

- Entradas, arquivos, identificadores e informações de perfil enviados pelo cliente não são confiáveis.
- A API deve validar identidade, permissão e vínculo com o recurso solicitado.
- Restrições visuais do frontend não substituem autorização no servidor.
- Testes de segurança devem utilizar dados fictícios e ambientes autorizados.
- Resultados positivos de CI e ausência de alertas conhecidos não comprovam ausência de vulnerabilidades.
- A implantação na OCI ainda está pendente. Controles de rede, TLS, IAM, backup e operação nessa infraestrutura precisam ser verificados após sua configuração.
- Esta modelagem não constitui teste de invasão completo, certificação de segurança ou parecer jurídico.

## 2. Arquitetura considerada

| Componente | Implementação e responsabilidade |
| --- | --- |
| Frontend | Next.js 15.5.28, React e TypeScript. Apresenta os fluxos e consome a API. |
| Backend | ASP.NET Core/.NET 10. Executa autenticação, autorização e regras dos processos acadêmicos. |
| Banco de dados | PostgreSQL 15 na configuração de desenvolvimento e nos testes de integração. |
| Armazenamento | Garage com API compatível com S3, acessado pelo backend por meio do AWSSDK.S3. |
| Assinaturas | O usuário baixa o documento, realiza a assinatura no portal externo Gov.br e envia o PDF assinado ao sistema. |
| Agenda | Geração de arquivos ICS e links para serviços de calendário. |
| Notificações | Envio de mensagens por SMTP. |
| Tarefas | Hangfire para processamento em segundo plano. |
| Observabilidade | Configurações de métricas, logs e traces com Prometheus, Grafana, Loki e Tempo. |
| CI/CD | GitHub Actions para validação, análise de segurança, construção de imagens e publicação no GHCR. |

MinIO é uma referência histórica da arquitetura. O serviço de objetos considerado nesta revisão é o Garage.

O fluxo de assinatura não pressupõe integração direta do backend com uma API SouGov. Da mesma forma, a geração de ICS e links de agenda não representa armazenamento no Google Drive.

Os perfis considerados incluem discente, docente/orientador, banca, coordenação, supervisão, biblioteca e administração, além dos participantes externos previstos nos fluxos. A autorização deve considerar também o vínculo com o TCC, curso, campus e estado do processo.

## 3. Ativos e impactos

| ID | Ativo | Requisitos de proteção | Possível impacto |
| --- | --- | --- | --- |
| AST-01 | Cadastros, contatos e vínculos acadêmicos | Confidencialidade, integridade e minimização | Exposição de dados pessoais e acesso fora do escopo autorizado. |
| AST-02 | Propostas, monografias e anexos | Integridade, disponibilidade e controle de acesso | Divulgação antecipada, substituição ou perda de produção acadêmica. |
| AST-03 | Avaliações, atas, decisões e estados do TCC | Autorização e rastreabilidade | Alteração indevida de resultados ou interrupção de processos. |
| AST-04 | PDFs assinados e identificação dos signatários | Integridade e validação de identidade | Aceitação de documento ou assinatura inadequados. |
| AST-05 | Senhas, tokens, códigos, cookies e credenciais | Sigilo, expiração e rotação | Apropriação de contas ou acesso a serviços internos. |
| AST-06 | Logs, traces e evidências | Integridade, acesso restrito e retenção | Exposição de informações ou dificuldade de investigar ações. |
| AST-07 | Código, dependências, imagens e automação | Origem verificável e revisão | Publicação de componente adulterado ou vulnerável. |
| AST-08 | Banco, armazenamento e recursos computacionais | Disponibilidade e recuperação | Indisponibilidade, perda de arquivos ou consumo abusivo de recursos. |

Dados pessoais devem ser classificados conforme seu conteúdo e finalidade. Não se presume que todo dado pessoal seja automaticamente um dado pessoal sensível.

## 4. Fluxos de dados e fronteiras de confiança

```mermaid
flowchart TB
    subgraph TB01["TB-01 — Cliente e rede não confiável"]
        U["Usuários e participantes externos"]
        FE["Frontend Next.js"]
        U -->|"F1: navegação e formulários"| FE
    end

    subgraph TB02["TB-02 — Aplicação"]
        API["API ASP.NET Core"]
        PDF["Processamento de PDFs"]
        JOB["Jobs Hangfire"]
        API -->|"F5: documentos"| PDF
        API -->|"F6: tarefas"| JOB
    end

    subgraph TB03["TB-03 — Serviços de dados"]
        DB[("PostgreSQL")]
        S3[("Garage / S3")]
    end

    subgraph TB04["TB-04 — Serviços externos"]
        GOV["Portal de assinatura Gov.br"]
        MAIL["SMTP"]
        CAL["Calendário / ICS"]
    end

    subgraph TB05["TB-05 — Observabilidade"]
        OBS["Métricas, logs, traces e painéis"]
    end

    subgraph TB06["TB-06 — Desenvolvimento e publicação"]
        GH["GitHub: código, PRs e Actions"]
        REG["GHCR: imagens"]
        GH -->|"F10: publicação após validação"| REG
    end

    FE -->|"F2: requisições, sessão e arquivos"| API
    API -->|"F3: dados e vínculos"| DB
    API -->|"F4: documentos e URLs temporárias"| S3
    JOB -->|"F6: persistência"| DB

    U -->|"F7: assinatura externa"| GOV
    GOV -->|"F7: documento devolvido ao usuário"| U

    FE -->|"F8: link ou arquivo de agenda"| CAL
    API -->|"F9: códigos e notificações"| MAIL
    JOB -->|"F9: notificações"| MAIL

    API -.->|"F11: telemetria"| OBS
    REG -.->|"F12: implantação posterior"| API
```

As fronteiras são lógicas. O diagrama não comprova isolamento físico, criptografia ou implantação na OCI.

| Fronteira | Requisito de segurança |
| --- | --- |
| Cliente → API | Validar entradas, autenticar e autorizar cada operação e objeto. |
| Aplicação → Dados | Aplicar mínimo privilégio, proteger credenciais e restringir exposição dos serviços. |
| Aplicação/cliente → Serviços externos | Minimizar dados compartilhados e validar arquivos e retornos. |
| Aplicação → Observabilidade | Evitar credenciais e conteúdo privado nos registros; controlar acesso e retenção. |
| Publicação → Execução | Conferir versão, origem, SHA e digest das imagens utilizadas. |

No desenvolvimento existem conexões HTTP locais. A proteção de transporte do ambiente implantado deve ser configurada e verificada separadamente.

## 5. Método STRIDE

| Categoria | Significado |
| --- | --- |
| S — Spoofing | Falsificação de identidade. |
| T — Tampering | Adulteração de dados ou componentes. |
| R — Repudiation | Contestação de ações sem evidência suficiente. |
| I — Information Disclosure | Divulgação indevida de informações. |
| D — Denial of Service | Indisponibilidade ou consumo abusivo de recursos. |
| E — Elevation of Privilege | Acesso ou ação além das permissões concedidas. |

Os controles são apresentados com seu alcance real. Um controle implementado em determinado fluxo não comprova proteção equivalente em todos os endpoints.

## 6. Ameaças, impactos e medidas de tratamento

| ID | Cenário | Impacto | Controle atual e pendência |
| --- | --- | --- | --- |
| S-01 | Envio de assinatura com identificador de outro usuário | Associação indevida de autoria | O controller compara o usuário informado com a identidade autenticada, e o caso de uso verifica a permissão para assinar. Manter testes negativos por documento, usuário e papel. |
| S-02 | PDF contém assinatura sem validação suficiente de integridade e identidade | Aceitação de assinatura inadequada | A validação examina tamanho, MIME e presença de assinatura. Isso não comprova validação criptográfica completa, cadeia de confiança, revogação ou identidade do signatário. Definir política e testes especializados. |
| S-03 | Token forjado, chave conhecida ou sessão com permissões antigas | Apropriação de conta ou privilégio | Há validação de assinatura, algoritmo, validade, issuer/audience e estado da conta. Configuração curta ou antiga é rejeitada. Manter rotação e inventário dos ambientes. |
| S-04 | Reutilização ou falsificação de comprovante de recuperação | Troca indevida de senha | Existem comprovante protegido, expiração e consumo transacional dos códigos, com testes de repetição e concorrência. Validar cookies e proteção do keyring no ambiente implantado. |
| T-01 | Substituição ou acesso indevido a objetos armazenados | Alteração, perda ou exposição de documentos | Uploads de TCC possuem autorização e nomes gerados no servidor. Revisar todos os fluxos, integridade, substituições e recuperação de versões. |
| T-02 | Captura ou adulteração de tráfego interno | Exposição de dados e credenciais | O transporte S3 depende do endpoint configurado; há HTTP local. TLS e segmentação da infraestrutura produtiva ainda precisam de comprovação. |
| T-03 | Conversão de HTML tenta acessar rede ou arquivos locais | SSRF ou leitura indevida | O conversor utiliza recurso offline e possui testes específicos. Verificar separadamente outros consumidores de URLs e arquivos. |
| R-01 | Contestação de autoria, conteúdo ou momento da assinatura | Dificuldade de reconstruir o ato | Registros existentes não comprovam trilha imutável ou carimbo confiável. Definir evidências necessárias, integridade e retenção. |
| R-02 | Logs insuficientes ou com dados excessivos | Investigação incompleta ou exposição por registros | Logs operacionais não equivalem a uma trilha formal de auditoria. Revisar eventos, identificadores, acesso e retenção. |
| I-01 | Consulta pública por e-mail retorna dados cadastrais | Enumeração e exposição de dados pessoais | Na referência analisada, o método não exige autenticação e o caso de uso retorna dados pessoais. Confirmar o alcance em ambiente autorizado e reduzir/restringir o contrato sem quebrar primeiro acesso. |
| I-02 | Consulta autenticada de cadastro de outro usuário por ID | Exposição fora do escopo permitido | A rota exige autenticação, mas o caminho examinado não recebe a identidade do solicitante para autorizar o objeto. Revisar autoacesso, exceções por papel e resposta mínima. |
| I-03 | Serviços internos ou painéis ficam expostos | Acesso administrativo ou degradação | Há restrições locais de portas e proteção do dashboard Hangfire. Validar firewall, redes e autenticação na implantação. |
| I-04 | Script malicioso acessa tokens ou dados no navegador | Roubo de sessão | Existem headers defensivos e CSP inicial; tokens permanecem acessíveis a JavaScript. Avaliar CSP e estratégia de sessão. Não houve demonstração de XSS nesta revisão. |
| D-01 | Tentativas repetidas de login e envio de códigos | Força bruta e consumo de recursos | Existe limiter público por IP, em memória e por instância. Avaliar abuso por conta, envio de e-mail e coordenação entre instâncias. |
| D-02 | Upload ou PDF malformado consome memória e CPU | Indisponibilidade | Existem limites em uploads de monografia; o fluxo de assinatura copia o arquivo antes de algumas validações. Uniformizar limites antes da leitura e testar parsers. |
| E-01 | Perfil válido acessa objetos de outro curso, campus ou participante | Acesso ou alteração indevidos | Existem verificações em determinados fluxos, mas não há comprovação de cobertura completa dos endpoints. Revisar matriz de autorização por objeto e vínculo. |
| E-02 | Dependência, imagem ou alteração inadequada chega à publicação | Distribuição de componente comprometido | Existem revisão obrigatória, gates, scanners e conferência de SHA/digests. Manter permissões mínimas e triagem; esses controles não eliminam todo risco da cadeia de software. |

Os cenários I-01 e I-02 possuem indícios identificados por análise estática. A reprodução dinâmica e a definição do alcance devem ocorrer em ambiente autorizado, com contas e dados fictícios.

## 7. Priorização DREAD

DREAD é utilizado como estimativa interna para orientar a análise. As notas não representam CVSS, exploração comprovada ou classificação oficial da OWASP.

As dimensões recebem valores de 1 a 10:

- **Da:** dano potencial.
- **Re:** reprodutibilidade.
- **Ex:** facilidade de exploração.
- **Af:** abrangência de usuários ou ativos afetados.
- **De:** facilidade de descoberta.

Cálculo: `(Da + Re + Ex + Af + De) / 5`.

Faixas internas:

- Crítica: a partir de 8,0.
- Alta: de 6,5 a menos de 8,0.
- Média: de 4,0 a menos de 6,5.
- Baixa: abaixo de 4,0.

| Cenário | Da | Re | Ex | Af | De | Média | Prioridade |
| --- | --- | --- | --- | --- | --- | --- | --- |
| I-01 — Consulta pública por e-mail | 7 | 9 | 9 | 8 | 9 | 8,4 | Crítica |
| S-02 — Validação incompleta de assinatura | 9 | 8 | 7 | 8 | 7 | 7,8 | Alta |
| I-02 — Autorização por objeto no cadastro | 7 | 8 | 8 | 8 | 8 | 7,8 | Alta |
| D-02 — Recursos consumidos por uploads | 7 | 7 | 6 | 8 | 6 | 6,8 | Alta |
| I-04 — Sessão acessível a JavaScript | 8 | 6 | 6 | 7 | 6 | 6,6 | Alta |
| R-01 — Evidência insuficiente do ato | 7 | 6 | 5 | 7 | 6 | 6,2 | Média |

As notas representam estimativas iniciais dos cenários, e não uma medição de risco residual após todos os controles. Devem ser revisadas após os testes.

A prioridade de I-01 considera a possibilidade de consulta sem credencial. S-02 considera o impacto em documentos acadêmicos. I-04 depende de execução de script, que não foi demonstrada nesta análise.

## 8. Controles e evidências

| Controle | Evidência |
| --- | --- |
| Validação JWT e revogação por mudanças na conta | `AuthenticationExtension.cs` e testes de configuração, assinatura, expiração e alterações de senha, perfil e estado. |
| Recuperação e consumo único de códigos | Testes de segurança da aplicação e de integração com PostgreSQL, incluindo repetição e concorrência. |
| Autorização de uploads de TCC | `TccUploadAuthorization` e testes de aluno, coordenação e administração. |
| Limites de upload | Teste `OversizedUploadIsRejectedBeforeReadingFileIntoMemory`, dentro do fluxo coberto. |
| Limitação de requisições | `OwnPasswordRateLimitExtensions.cs` e teste `PublicAuthenticationThrottlesAndDoesNotTrustSpoofedForwardedHeaders`. |
| Restrição de CORS | Teste `ProductionCorsAllowsOnlyConfiguredOrigin`. |
| Conversão sem recursos externos | `OfflinePdfResourceRetriever.cs` e `PdfResourceSecurityTests.cs`. |
| Identidade no envio de assinatura | Comparação entre a identidade autenticada e o UserId em `SignatureController.cs`. |
| Validação da entrega | CI, publicação e release vinculados abaixo. |

### 8.1 Referências da implementação

- [Release 2.14.0](https://github.com/ifpebj-ti/gestao-tccs/releases/tag/2.14.0).
- [CI da main](https://github.com/ifpebj-ti/gestao-tccs/actions/runs/43742819872).
- [Publicação da release](https://github.com/ifpebj-ti/gestao-tccs/actions/runs/43742819831).
- [Autenticação JWT](https://github.com/ifpebj-ti/gestao-tccs/blob/e18544f81c815925d9c42027806eed73b80cfbce/backend/gestaotcc.WebApi/Config/AuthenticationExtension.cs).
- [Controller de usuários](https://github.com/ifpebj-ti/gestao-tccs/blob/e18544f81c815925d9c42027806eed73b80cfbce/backend/gestaotcc.WebApi/Controllers/UserController.cs).
- [Controller de assinaturas](https://github.com/ifpebj-ti/gestao-tccs/blob/e18544f81c815925d9c42027806eed73b80cfbce/backend/gestaotcc.WebApi/Controllers/SignatureController.cs).
- [Caso de uso de assinatura](https://github.com/ifpebj-ti/gestao-tccs/blob/e18544f81c815925d9c42027806eed73b80cfbce/backend/gestaotcc.Application/UseCases/Signature/SignSignatureUseCase.cs).
- [Configuração do armazenamento](https://github.com/ifpebj-ti/gestao-tccs/blob/e18544f81c815925d9c42027806eed73b80cfbce/backend/gestaotcc.WebApi/Config/StorageExtension.cs).
- [Testes de integração](https://github.com/ifpebj-ti/gestao-tccs/tree/e18544f81c815925d9c42027806eed73b80cfbce/backend/gestaotcc.Test/Integration).

### 8.2 Limites das evidências

Na validação da entrega foram registrados 573 testes backend, 107 testes frontend e cobertura backend de 95,96%.

Esses resultados não representam cobertura integral da matriz de ameaças. O DAST temporário não configura sessão autenticada nem percorre todos os fluxos de assinatura e armazenamento. Autorização por objeto, perfis e vínculos exige testes específicos.

## 9. Plano de tratamento

| Prioridade | Ação | Ameaças | Critério de aceite |
| --- | --- | --- | --- |
| Imediata de análise | Revisar consultas de usuários e autorização por objeto | I-01, I-02, E-01 | Respostas mínimas, matriz de acesso e testes negativos entre contas de escopos diferentes, preservando login e primeiro acesso. |
| Alta | Definir política e validação de PDFs assinados | S-02, R-01 | Critérios de integridade, confiança e identidade documentados e testados com arquivos válidos e inválidos. |
| Alta | Uniformizar limites e processamento de arquivos | D-02, T-01 | Arquivos excessivos recusados antes da cópia integral e tratamento de documentos malformados e concorrência. |
| Alta de projeto | Revisar sessão no navegador e CSP | I-04 | Proteção compatível com os fluxos existentes, testes de regressão e risco residual documentado. |
| Infraestrutura | Configurar transporte, segmentação e recuperação | T-02, I-03 | Evidências do ambiente implantado, controle administrativo e restauração testada. |
| Contínua | Revisar logs e trilha de ações | R-01, R-02 | Eventos necessários definidos, sem segredos, com acesso, integridade e retenção adequados. |
| Contínua | Manter testes negativos, rotação, scanners e revisão | S-03, S-04, D-01, T-03, E-02 | Evidências vinculadas ao commit e ambiente, com achados triados e ações acompanhadas. |

Os responsáveis e prazos de cada ação devem ser definidos no planejamento da equipe. A documentação de um controle não substitui sua implementação ou validação.

### 9.1 Acompanhamento relacionado

- [#794 — Verificação da rotação da chave JWT antiga](https://github.com/ifpebj-ti/gestao-tccs/issues/794).
- [#705 — Implantação e infraestrutura](https://github.com/ifpebj-ti/gestao-tccs/issues/705).
- [#825 — Avaliação da migração para Next.js 16](https://github.com/ifpebj-ti/gestao-tccs/issues/825).
- [#826 — Compatibilidade para migração ao TypeScript 7](https://github.com/ifpebj-ti/gestao-tccs/issues/826).

As issues de migração de ferramentas não representam, por si só, vulnerabilidades ou resolução das ameaças deste documento.

## 10. Dados pessoais e responsabilidades

Cadastros, documentos e registros devem possuir finalidade, acesso, retenção e compartilhamento definidos pelos responsáveis institucionais.

As medidas técnicas desta modelagem apoiam a proteção dos dados, mas não constituem declaração de conformidade integral com a LGPD nem garantia de validade jurídica das assinaturas.

Ocorrências reais devem seguir os canais institucionais e a [Política de Segurança do projeto](https://github.com/ifpebj-ti/gestao-tccs/blob/e18544f81c815925d9c42027806eed73b80cfbce/SECURITY.md).

## 11. Manutenção e histórico

Esta página é a referência única da modelagem de ameaças.

O modelo deve ser revisado quando houver:

- Novos perfis, endpoints ou integrações.
- Mudanças em autenticação, autorização, assinatura ou armazenamento.
- Implantação ou alteração da infraestrutura.
- Incidente ou achado relevante de segurança.
- Migração de componentes que altere fluxos ou controles.

Cada revisão deve atualizar a referência de código, os controles, as evidências e as pendências. O estado de uma ameaça não deve ser transportado automaticamente entre versões sem nova verificação.

Os artefatos originais do Threat Dragon são mantidos como histórico:

- [PDF original](https://github.com/user-attachments/files/19758696/modelo_ameacas_gestao_tccs.pdf).
- [JSON original](https://github.com/user-attachments/files/19758700/modelo_ameacas_gestao_tccs.json).

Esses arquivos não foram regenerados para esta revisão. O diagrama apresentado nesta página representa a arquitetura considerada na análise atual.

## 12. Referências metodológicas

- [OWASP — Threat Modeling](https://owasp.org/www-community/Threat_Modeling).
- [Microsoft — Categorias STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).
- [OWASP API1:2023 — Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/).