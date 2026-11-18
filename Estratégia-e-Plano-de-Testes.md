# Estratégia e Plano de Testes

## 1. Objetivo

Definir a estratégia de verificação do Gradusflow — Sistema de Gestão de TCCs, estabelecendo escopo, tipos de teste, critérios de aprovação, procedimentos de execução e evidências necessárias para acompanhar a qualidade do sistema.

Os testes devem verificar regras de negócio, integração entre componentes, controles de segurança e funcionamento dos fluxos acadêmicos. A cobertura de código é um indicador complementar e não substitui a avaliação dos cenários exercitados.

## 2. Escopo

A estratégia abrange:

- Backend em C# e ASP.NET Core.
- Persistência em PostgreSQL.
- Frontend em TypeScript, React e Next.js.
- Integrações de armazenamento e e-mail.
- Autenticação, autorização e recuperação de acesso.
- Geração, assinatura, envio e download de documentos.
- Scripts e workflows de CI/CD.
- Construção e inicialização das imagens AMD64 e ARM64.
- Verificação funcional após implantação.
- Avaliação básica de desempenho e observabilidade.

As quantidades de testes e os resultados de execução devem ser consultados nos relatórios do commit analisado. Este documento não fixa um total permanente de testes.

## 3. Abordagem e priorização

A priorização considera o impacto de uma falha sobre os usuários, os dados e a continuidade do processo acadêmico.

| Prioridade | Áreas | Verificação esperada |
| --- | --- | --- |
| Crítica | Autenticação, recuperação de senha, autorização e acesso a documentos | Fluxos válidos, entradas inválidas, acesso indevido, expiração, reutilização e revogação |
| Alta | Propostas, participantes, orientação, assinaturas, avaliação e conclusão do TCC | Regras de negócio, transições de estado, persistência e integração |
| Alta | Publicação, migrações e configuração dos serviços | Construção, inicialização e compatibilidade do ambiente |
| Média | Filtros, navegação, formulários e apresentação | Resultados, validações, estados de erro e usabilidade |
| Conforme o risco | Desempenho e operação | Tempos de resposta, erros, consumo de recursos e recuperação |

Correções de defeitos devem incluir testes de regressão quando houver um cenário reproduzível adequado à automação.

## 4. Tipos de teste e ferramentas

| Tipo | Objetivo | Ferramentas e abordagem |
| --- | --- | --- |
| Unitário de backend | Verificar regras de negócio de forma isolada | xUnit, NSubstitute e FluentAssertions |
| Integração HTTP | Verificar endpoints, autenticação, serialização e respostas | Infraestrutura de testes ASP.NET Core e cenários em `gestaotcc.Test` |
| Integração com banco | Verificar persistência, migrações, transações e concorrência | PostgreSQL temporário e Entity Framework Core |
| Contrato de integração | Verificar o comportamento esperado dos gateways | Testes de contrato, dublês e cenários controlados |
| Frontend automatizado | Verificar funções, validações, navegação e padrões cobertos pela suíte | Node.js Test Runner e scripts existentes |
| Funcional em navegador | Verificar interação e fluxos completos | Execução manual e scripts específicos de navegador |
| Segurança | Detectar padrões inseguros, dependências vulneráveis, segredos e falhas observáveis | Semgrep, Opengrep, Gitleaks, Trivy, auditorias npm/NuGet e OWASP ZAP |
| Automação | Verificar scripts de publicação, cobertura e segurança | Node.js Test Runner, Python unittest, Actionlint e ShellCheck |
| Compatibilidade de imagens | Verificar construção e inicialização por arquitetura | Docker Buildx, QEMU e smoke tests |
| Carga | Medir comportamento sob volumes crescentes | k6, com execução e relatório próprios |

### 4.1 Limites das evidências

Os testes automatizados do frontend não equivalem, por si só, a uma suíte completa de testes ponta a ponta em navegador.

Testes com gateways simulados verificam o comportamento da aplicação sob condições controladas, mas não comprovam a disponibilidade do serviço externo.

O DAST da esteira utiliza ambiente temporário. Sua aprovação não substitui a verificação da configuração da aplicação implantada na Oracle.

A validação ARM64 com QEMU comprova o comportamento no ambiente emulado utilizado, sem substituir medições no hardware de destino.

## 5. Matriz de cenários

A matriz define os cenários que devem orientar a manutenção e a evolução dos testes. Não representa uma declaração de que todos estão automatizados ou aprovados.

| Área | Cenários principais | Resultado esperado |
| --- | --- | --- |
| Usuários e perfil | Cadastro, duplicidade, consulta, filtros e edição permitida | Dados consistentes, validações aplicadas e informações limitadas ao acesso autorizado |
| Autenticação | Credenciais válidas e inválidas, conta inativa, primeiro acesso e token inválido | Acesso concedido somente nas condições autorizadas |
| Senhas e códigos | Troca ativa, recuperação, expiração, código inválido, reutilização e concorrência | Alteração autorizada e consumo único dos códigos |
| Sessões | Expiração e alterações de senha, perfil, status ou escopo | Sessões incompatíveis com o estado atual da conta recusadas |
| Propostas | Criação, edição, participação em grupo, convites e decisões | Regras de participação e transições aplicadas corretamente |
| Orientação e gestão | Aprovações, mudanças de orientação e cancelamentos | Operações permitidas apenas aos envolvidos e perfis autorizados |
| TCC e workflow | Consulta, etapas, pendências e conclusão | Estado e informações coerentes com as ações realizadas |
| Defesa e banca | Cadastro, agendamento, convites e avaliações | Dados vinculados ao TCC correto e operações restritas aos participantes autorizados |
| Documentos e assinaturas | Geração, preenchimento, assinatura, consulta e download | Integridade do fluxo e acesso restrito aos documentos |
| Uploads | PDF válido, formato inválido, conteúdo truncado, excesso de tamanho e vínculo incorreto | Arquivos indevidos recusados e envio válido preservado |
| Persistência | Migrações, gravação, rollback e solicitações concorrentes | Consistência dos dados e ausência de consumo duplicado |
| Integrações | Sucesso, indisponibilidade e falha de armazenamento ou e-mail | Respostas controladas e comportamento consistente |
| Interface | Navegação por perfil, formulários, abas, filtros e estados vazios | Fluxos compreensíveis e validações adequadas |
| Segurança de saída | Erros, cabeçalhos, conteúdo HTML e conversão de PDF | Ausência de detalhes internos indevidos e aplicação dos controles previstos |
| Publicação | Versão, imagens, arquitetura e inicialização | Artefatos coerentes com o commit e a release |
| Operação | Acesso externo, conectividade, logs, métricas e traces | Ambiente funcional e observável |

Os resultados HTTP e as regras detalhadas devem seguir o contrato atual da API. Comportamentos históricos incorretos não devem ser preservados como critérios de sucesso.

## 6. Ambientes e dados de teste

### 6.1 Desenvolvimento e CI

Os testes devem utilizar dados sintéticos e serviços isolados.

A esteira disponibiliza PostgreSQL temporário para os cenários de integração. Esses testes utilizam a variável `GRADUS_PROPOSAL_TEST_DATABASE`.

Alguns cenários exigem especificamente:

- Host: `127.0.0.1`.
- Porta: `55439`.
- Banco: `gradus_proposal_test`.

Os testes podem criar e remover esquemas temporários. Nunca configurar a variável com o banco de desenvolvimento compartilhado ou de produção.

Sem a configuração exigida, cenários PostgreSQL podem ser ignorados. Uma execução com esses cenários ignorados não comprova persistência e concorrência.

### 6.2 Ambiente implantado

A aplicação implantada na Oracle deve passar por verificação funcional após atualizações.

Utilizar contas e documentos de demonstração autorizados. Testes de carga, scanners e operações destrutivas precisam de ambiente e janela de execução acordados, evitando impacto sobre usuários.

### 6.3 Proteção das evidências

Não incluir senhas, tokens, arquivos `.env`, documentos privados ou dados reais em relatórios, screenshots, issues e logs de testes.

## 7. Critérios de entrada

Antes de validar uma alteração:

- O comportamento esperado e os critérios de aceite devem estar definidos.
- A branch deve estar atualizada com a base apropriada.
- As dependências e configurações necessárias devem estar disponíveis.
- Os dados de teste devem estar preparados.
- O ambiente deve estar isolado das informações de produção.
- As limitações da execução devem estar identificadas.

## 8. Verificações antes de abrir uma PR

Executar as verificações aplicáveis à alteração:

| Alteração | Verificações mínimas |
| --- | --- |
| Backend | Build, testes afetados e suíte de regressão apropriada |
| Persistência ou migrações | Testes PostgreSQL e revisão da aplicação das migrações |
| Frontend | Testes, lint, TypeScript, build e exercício local do fluxo alterado |
| Autenticação, permissões ou documentos | Cenários válidos e negativos, incluindo acesso indevido |
| Scripts ou workflows | Testes da automação e validação de sintaxe |
| Documentação | Conteúdo, links, comandos e renderização |

A PR deve informar o que foi executado, os resultados e eventuais limitações. Verificações não realizadas não devem ser apresentadas como aprovadas.

## 9. Verificações obrigatórias no CI

O workflow de integração contínua reúne:

1. Testes dos scripts Node.js e Python.
2. Validação dos workflows e scripts shell.
3. Build do backend.
4. Testes unitários e de integração com PostgreSQL.
5. Verificação de cobertura do backend.
6. Auditoria de dependências NuGet.
7. Testes, lint, build e verificação de tipos do frontend.
8. Verificação HTTP dos cabeçalhos defensivos.
9. Auditoria de dependências npm.
10. Análise estática com Semgrep e Opengrep.
11. Varredura do histórico em busca de segredos.
12. Análise de dependências e geração de SBOM.
13. DAST em ambiente temporário.
14. Quality Gate exigindo sucesso dos jobs obrigatórios.

Os scans de imagens e a validação de publicação também devem ser conferidos nos workflows correspondentes à release.

## 10. Cobertura

O limite implementado na esteira é de **95% de cobertura global de sequências do backend**.

A medição:

- Utiliza relatórios OpenCover produzidos pelo Coverlet.
- Agrega os pontos de sequência visitados e totais dos relatórios encontrados.
- Reprova quando o resultado fica abaixo do limite.
- Não arredonda o percentual para cima para aprovar a execução.
- Disponibiliza o percentual inteiro arredondado para baixo para atualização do badge.

A cobertura inclui o código exercitado pelos testes executados, inclusive testes de integração. Não deve ser apresentada como cobertura exclusivamente unitária.

Não há, neste plano, comprovação de uma meta percentual de cobertura do frontend aplicada pelo CI.

Cobertura elevada não demonstra ausência de defeitos. A revisão também deve considerar a qualidade das asserções, os fluxos críticos e os cenários negativos.

## 11. Execução local

Os exemplos abaixo utilizam PowerShell e devem ser executados a partir da raiz do repositório.

### 11.1 Backend

Pré-requisitos: SDK .NET 10 e PostgreSQL descartável para os cenários de integração.

Configure `GRADUS_PROPOSAL_TEST_DATABASE` no terminal com a conexão do banco temporário antes da execução completa.

```powershell
Push-Location backend

dotnet restore --configfile NuGet.Public.config
dotnet build --no-restore --configuration Release

dotnet test --no-build --configuration Release `
  --collect:"XPlat Code Coverage" `
  --settings coverlet.runsettings `
  --results-directory coverage `
  --logger "trx;LogFileName=tests.trx"

Pop-Location
```

Para aplicar o mesmo gate de cobertura, com Python e as dependências disponíveis:

```powershell
python -m pip install --require-hashes -r scripts/requirements-security.txt
python scripts/check-coverage.py backend/coverage 95
```

Utilizar um diretório de resultados limpo por execução para evitar a agregação acidental de relatórios antigos.

### 11.2 Frontend

Pré-requisitos: Node.js e npm compatíveis com o workflow do projeto, que atualmente utiliza Node.js 24.

```powershell
Push-Location frontend

npm ci
npm run lint
npm run test:ui
npm run build
npx --no-install tsc --noEmit --incremental false
node ../scripts/verify-security-headers.cjs .
npm audit --audit-level=high

Pop-Location
```

As variáveis necessárias ao build devem seguir a configuração do ambiente de teste. Não utilizar credenciais ou endpoints de produção desnecessariamente.

### 11.3 Automação

```powershell
node --test scripts/tests/*.test.cjs

python -m pip install --require-hashes -r scripts/requirements-security.txt
python -m unittest discover -s scripts/tests -p "test_*.py"
```

Actionlint, ShellCheck e scanners devem seguir as versões e os comandos definidos nos workflows.

## 12. Validação funcional após implantação

Após publicar ou atualizar a aplicação na Oracle, registrar:

- Versão ou commit implantado.
- Endereço e data da verificação.
- Acesso externo ao frontend.
- Certificado HTTPS e redirecionamentos esperados.
- Comunicação entre frontend e API.
- Login e navegação por perfis representativos.
- Consulta e atualização de um fluxo acadêmico de demonstração.
- Upload e download de documento autorizado.
- Rejeição de acesso indevido a documento ou operação.
- Integração de e-mail, quando configurada.
- Ausência de erros inesperados nos logs.
- Recebimento de métricas e traces, quando habilitados.

A aprovação deve ser registrada por cenário. A disponibilidade da página inicial, isoladamente, não comprova o funcionamento completo do sistema.

## 13. Testes de carga

O teste básico com k6 deve ter script versionado e relatório próprio.

O planejamento deve definir:

- Ambiente e autorização para execução.
- Endpoints e fluxos exercitados.
- Dados e contas de teste.
- Quantidade de usuários virtuais ou taxa de requisições.
- Duração e progressão da carga.
- Critérios de interrupção.
- Limites de aceitação acordados para o cenário.

Registrar, no mínimo:

- Requisições realizadas.
- Taxa de erros.
- Tempos de resposta, incluindo percentis.
- Uso de CPU e memória, quando disponível.
- Gargalos e componente que apresentou degradação.
- Limitações e sugestões de melhoria.

A execução com carga baixa, média e mais intensa deve usar valores adequados ao ambiente. A exigência acadêmica é medir e analisar; não se deve afirmar capacidade de atendimento sem medição.

A existência desta seção não representa teste de carga executado.

## 14. Resultados e evidências

| Evidência | Onde consultar |
| --- | --- |
| Resultado dos testes de backend | Logs e arquivos TRX do artefato `backend-evidence` |
| Cobertura | Relatórios OpenCover, log do gate e resumo da execução |
| Testes, lint, build e tipos do frontend | Logs do job `frontend-ci` |
| Auditoria npm | Artefato `frontend-evidence` |
| Análise estática | Artefato `sast-evidence` |
| Dependências, segredos e SBOM | Artefato `sca-secrets-evidence` |
| DAST | Artefato `dast-evidence` |
| Imagens e arquiteturas | Logs dos workflows e manifestos publicados |
| Validação funcional | Checklist, screenshots ou demonstração vinculados à entrega |
| Carga | Script e relatório do cenário executado |

Os artefatos indicados no workflow de CI possuem retenção configurada de 14 dias. Evidências necessárias à avaliação e ao acompanhamento de longo prazo devem ser preservadas em local apropriado, sem dados sensíveis.

### 14.1 Modelo de registro

| Campo | Informação |
| --- | --- |
| Data | Data da execução |
| Versão | Commit, branch ou release |
| Ambiente | Local, CI ou ambiente implantado |
| Cenário | Objetivo e condições do teste |
| Resultado | Aprovado, reprovado, bloqueado ou não executado |
| Testes ignorados | Quantidade e justificativa, quando houver |
| Evidência | Link da execução ou relatório |
| Defeito relacionado | Issue, quando aplicável |
| Responsável | Pessoa que executou ou revisou |

## 15. Tratamento de falhas

Cada defeito deve registrar:

- Contexto e versão afetada.
- Passos de reprodução.
- Resultado esperado e observado.
- Impacto e prioridade.
- Evidências sem dados sensíveis.
- Correção e teste de regressão, quando aplicável.

Falhas de infraestrutura devem ser diferenciadas de defeitos da aplicação, mas não podem ser tratadas automaticamente como testes aprovados.

Testes ignorados, scanners interrompidos e relatórios ausentes precisam de análise explícita.

## 16. Critérios de aprovação

Uma alteração pode ser considerada validada quando:

- Os critérios de aceite foram atendidos.
- As verificações aplicáveis passaram.
- O CI obrigatório foi aprovado no commit correspondente.
- A cobertura atende ao gate.
- Não existem falhas de teste sem tratamento.
- Não houve exclusão ou enfraquecimento injustificado dos testes.
- Os achados de segurança foram tratados conforme os gates.
- A revisão por outra pessoa foi concluída.
- A documentação afetada foi atualizada.

A aprovação do CI não substitui a homologação funcional ou a verificação do ambiente implantado.

## 17. Rastreabilidade

Para funcionalidades relevantes, manter a relação:

**Issue ou história → branch → PR → testes → pipeline → demonstração → release, quando aplicável.**

A evidência deve permitir identificar qual comportamento foi solicitado, como foi verificado e em qual versão foi entregue.

## 18. Manutenção do plano

Atualizar este documento quando houver mudanças nos fluxos, ferramentas, ambientes, requisitos de segurança ou critérios de aprovação.

A suíte automatizada versionada é a referência executável dos cenários implementados. Este plano organiza a estratégia, os critérios e as responsabilidades de verificação.