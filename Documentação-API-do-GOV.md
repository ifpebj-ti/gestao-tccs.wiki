## Guia Completo para Integração: API de Assinatura Digital e Login Único Gov.br

Este guia detalha o processo de solicitação e integração com os serviços de Identidade Digital da plataforma Gov.br, incluindo o Login Único e a Assinatura Eletrônica.

### 1. Quem Pode Utilizar Este Serviço?

O serviço está disponível para:

- **Órgãos da administração pública direta, autárquica e fundacional** de todos os poderes (Executivo, Legislativo e Judiciário).
- **Empresas públicas** da União, dos Estados, do Distrito Federal e dos Municípios.

> ⚠️ **Atenção, Municípios!**
> Para que um órgão municipal possa realizar a integração, é indispensável que a prefeitura tenha formalizado a adesão à Rede Nacional de Governo Digital (Rede Gov.br). Gestores municipais devem verificar essa condição antes de iniciar o processo.

### 2. Requisitos Essenciais para a Solicitação

Antes de iniciar, garanta que os seguintes requisitos sejam atendidos:

- **Responsável pela Solicitação:** O pedido deve ser iniciado por um agente público ou gestor do serviço que será integrado.
- **Conta Gov.br de Nível Elevado:** O solicitante precisa ter uma conta Gov.br de nível **Prata** ou **Ouro** para preencher o formulário.
- **Ordem de Integração:** A integração com o **Login Único é um pré-requisito obrigatório** para solicitar o acesso à API de Assinatura Digital. A autenticação do usuário sempre precede a assinatura.
- **Uma Solicitação por Produto:** Cada produto (Login Único, Assinatura Digital, etc.) exige uma requisição separada no sistema.

### 3. O Processo de Integração em 4 Etapas

O fluxo de integração é dividido em quatro fases principais, desde o pedido inicial até a disponibilização do serviço para a sociedade.

---

### 🥇 Etapa 1: Solicitação e Envio dos Dados

Nesta fase inicial, o órgão formaliza o interesse e fornece as informações essenciais para o projeto.

1.  **Acesse o Portal de Solicitação:** Utilize o link direto para [Iniciar a Solicitação](https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/transformacao-digital/servico-de-integracao-aos-produtos-de-identidade-digital-gov.br).
2.  **Login:** Autentique-se com sua conta Gov.br (nível Prata ou Ouro).
3.  **Preenchimento do Formulário:** Complete todos os campos com os dados do órgão, do solicitante, dos responsáveis (negocial e técnico) e as informações técnicas do sistema a ser integrado.

---

### 🥈 Etapa 2: Análise e Credenciais de Homologação

A equipe do Gov.br analisará a viabilidade e a conformidade da sua solicitação.

1.  **Análise da Demanda:** Um Gerente de Projeto da Diretoria de Identidade Digital avaliará a solicitação.
2.  **Geração das Credenciais:** Após a aprovação, a equipe de plataformas gerará as credenciais de **Homologação** (também conhecidas como *Client ID* e *Client Secret*).
3.  **Envio:** As credenciais de homologação são enviadas ao solicitante para que a equipe técnica possa começar o desenvolvimento.

---

### 🥉 Etapa 3: Desenvolvimento e Testes

Com as credenciais de homologação em mãos, a equipe técnica do seu órgão inicia o trabalho de integração.

1.  **Desenvolvimento:** A equipe técnica implementa a conexão entre o sistema do órgão e a API do Gov.br.
2.  **Canal de Dúvidas:** Qualquer dúvida técnica durante esta fase pode ser sanada diretamente no canal de comunicação da solicitação.
3.  **Finalização e Validação:** Ao concluir os testes, o órgão preenche um formulário eletrônico (disponibilizado no processo) para indicar que o sistema está **pronto para a homologação final**.
4.  **Envio dos Dados de Produção:** Junto com a validação, são enviados os dados técnicos finais para a geração das credenciais de produção.

---

### 🏁 Etapa 4: Entrada em Produção

Esta é a fase final, onde o serviço integrado é finalmente disponibilizado ao público.

1.  **Recebimento das Credenciais de Produção:** Após a validação da etapa anterior, o órgão recebe as credenciais finais.
2.  **Lançamento:** O serviço é configurado com as novas credenciais e disponibilizado para a sociedade.
3.  **Comunicação:** O órgão deve informar a data oficial de entrada em produção.
4.  **Avaliação e Encerramento:** O processo é avaliado e a demanda é formalmente encerrada.
5.  **Divulgação:** Recomenda-se preparar materiais para divulgar a novidade em canais de comunicação e mídias sociais, destacando a facilidade e segurança do novo acesso.

### 4. Detalhamento dos Dados Solicitados no Formulário

O preenchimento correto e completo é crucial para a agilidade do processo.

#### 🔹 Seção 1: Dados do Órgão e do Solicitante

- **Dados Pessoais:** CPF, Nome Completo, E-mail Corporativo e Celular do agente público que está preenchendo o formulário.
- **Dados da Instituição:** CNPJ, Nome do Órgão, Unidade Requisitante, Poder (Executivo, Legislativo, Judiciário), Esfera (Federal, Estadual, Municipal), e a localização (Estado, Município, Código IBGE, Região).
- **Departamento:** Nome completo, sem siglas, da área responsável pela solicitação.

#### 🔹 Seção 2: Dados dos Responsáveis Funcionais

É fundamental designar dois perfis de responsabilidade para o projeto.

- **Responsável Negocial:** O gestor do serviço. É o ponto de contato para decisões estratégicas, regras de negócio e alinhamento institucional. (Nome, Cargo, E-mail, Celular, Matrícula).
- **Responsável Técnico:** O líder da equipe de TI ou o desenvolvedor principal. É o ponto de contato para as questões de implementação, testes e suporte técnico. (Nome, Cargo, E-mail, Celular, CPF, Matrícula).

#### 🔹 Seção 3: Questionário de Análise do Serviço

Responda com "Sim" ou "Não". As respostas ajudam a equipe Gov.br a classificar a criticidade e a natureza do seu serviço.

- **O serviço oferece benefício direto ao cidadão/sociedade?** (Ex: emissão de certidões, agendamentos).
- **O serviço possui concorrência financeira?** (Envolve taxas, pagamentos ou transações financeiras?).
- **Seu sistema solicita ou apresenta dados sensíveis?** (Conforme a LGPD, dados sobre saúde, biometria, origem racial ou étnica, etc.).
- **Seu sistema paga algum benefício?** (Ex: benefícios sociais, aposentadorias, bolsas).

### 5. Links e Contato

- **🔗 Iniciar uma nova solicitação:** [Portal de Serviços de Integração Gov.br](https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/transformacao-digital/servico-de-integracao-aos-produtos-de-identidade-digital-gov.br)
- **🔗 Acompanhar solicitações existentes:** [Portal de Acompanhamento](https://solicitacao.servicos.gov.br/processos)
- **📧 Contato para Dúvidas:** Para questões sobre o processo ou os produtos de identidade digital, entre em contato com a equipe responsável pelo e-mail: `integracaoid@economia.gov.br`