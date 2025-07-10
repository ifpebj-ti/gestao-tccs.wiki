# Plano de Testes

Este documento detalha os cenários de teste para as funcionalidades do sistema, organizados por casos de uso. O objetivo é alcançar no mínimo **70% de cobertura de código** para garantir a qualidade e robustez da aplicação.

## Visão Geral dos Testes por Caso de Uso

| Caso de Uso | Número de Testes |
| --- | --- |
| Usuário (User) | 14 |
| TCC | 44 |
| Assinatura (Signature) | 19 |
| Código de Acesso (Access Code) | 9 |
| Autenticação (Auth) | 17 |
| Home | 5 |
| Perfil (Profile) | 2 |
| **Total Geral** | 110 |

## Detalhes dos Testes por Caso de Uso

### Casos de Uso de Usuário (User Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Tenta criar um usuário com um e-mail que já existe. | Tenta criar um usuário com um e-mail que já existe. | Retorna falha (`IsFailure = true`), mensagem de erro e status 404. O método Save do `userGateway` não deve ser chamado. |
| Cria um novo usuário que é apenas estudante e não possui um convite TCC existente. | Cria um novo usuário que é apenas estudante e não possui um convite TCC existente. | Retorna sucesso (`IsSuccess = true`). O usuário é salvo, e um e-mail com o template "ADD-USER-TCC" é enviado para o estudante. |
| Cria um novo usuário estudante que possui um convite TCC, mas o TCC referenciado no convite não existe. | Cria um novo usuário estudante que possui um convite TCC, mas o TCC referenciado no convite não existe. | Retorna sucesso (`IsSuccess = true`). O usuário é salvo, um e-mail com o template "ADD-USER-TCC" é enviado para o estudante, e o TCC não é atualizado. |
| Cria um novo usuário que não é apenas estudante (ex: professor). | Cria um novo usuário que não é apenas estudante (ex: professor). | Retorna sucesso (`IsSuccess = true`). O usuário é salvo, e um e-mail com o template "CREATE-USER" é enviado para o usuário. Nenhum método relacionado a convites TCC ou atualização de TCC é chamado. |
| Tenta criar um usuário estudante e o envio de e-mail falha. | Tenta criar um usuário estudante e o envio de e-mail falha. | Retorna falha (`IsFailure = true`) com a mensagem e status do erro de envio de e-mail. O usuário ainda é salvo. |
| Tenta criar um usuário de outro perfil (ex: coordenador) e o envio de e-mail falha. | Tenta criar um usuário de outro perfil (ex: coordenador) e o envio de e-mail falha. | Retorna falha (`IsFailure = true`) com a mensagem e status do erro de envio de e-mail. O usuário ainda é salvo. |
| Cria um usuário estudante que pertence a um TCC com múltiplos convites, mas nem todos os usuários dos convites foram adicionados. | Cria um usuário estudante que pertence a um TCC com múltiplos convites, mas nem todos os usuários dos convites foram adicionados. | Retorna sucesso (`IsSuccess = true`). O TCC é atualizado, mas seu `Step` permanece como `PROPOSAL_REGISTRATION` (não avança para `START_AND_ORGANIZATION`). |
| Filtra usuários por email, nome, registro e perfil, e encontra usuários correspondentes. | Filtra usuários por email, nome, registro e perfil, e encontra usuários correspondentes. | Retorna sucesso (`IsSuccess = true`) com uma lista de DTOs de usuários correspondentes ao filtro, incluindo seus perfis e cursos. |
| Filtra usuários, mas nenhum corresponde aos critérios. | Filtra usuários, mas nenhum corresponde aos critérios. | Retorna sucesso (`IsSuccess = true`) com uma lista vazia de usuários. |
| Filtra um usuário que possui múltiplos perfis. | Filtra um usuário que possui múltiplos perfis. | Retorna sucesso (`IsSuccess = true`) com o DTO do usuário, onde o campo `Profile` reflete o primeiro perfil associado ao usuário na lista de perfis. |
| Busca um usuário por um e-mail existente. | Busca um usuário por um e-mail existente. | Retorna sucesso (`IsSuccess = true`) com os dados do usuário encontrado. |
| Busca um usuário por um e-mail que não existe. | Busca um usuário por um e-mail que não existe. | Retorna falha (`IsFailure = true`), sem dados, com detalhes de erro (status 404) e uma mensagem indicando que o usuário não foi encontrado. |
| Busca um usuário por um ID existente. | Busca um usuário por um ID existente. | Retorna sucesso (`IsSuccess = true`) com os dados do usuário encontrado. |
| Busca um usuário por um ID que não existe. | Busca um usuário por um ID que não existe. | Retorna falha (`IsFailure = true`), sem dados, com detalhes de erro (status 404) e uma mensagem indicando que o usuário não foi encontrado. |

### Casos de Uso de TCC (TCC Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Tenta aprovar o cancelamento de um TCC que não existe. | Tenta aprovar o cancelamento de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado". |
| Tenta aprovar o cancelamento de um TCC que não possui uma solicitação de cancelamento pendente. | Tenta aprovar o cancelamento de um TCC que não possui uma solicitação de cancelamento pendente. | Retorna falha (`IsSuccess = false`), status 409 e mensagem "TCC não possui solicitação de cancelamento". |
| Aprova o cancelamento de um TCC com uma solicitação válida. | Aprova o cancelamento de um TCC com uma solicitação válida. | Retorna sucesso (`IsSuccess = true`), o status do TCC muda para "CANCELED" e o status da solicitação de cancelamento para "APPROVED". O método `Update` do `tccGateway` é chamado. |
| Ocorre uma exceção durante a atualização do TCC após a aprovação. | Ocorre uma exceção durante a atualização do TCC após a aprovação. | Retorna falha (`IsSuccess = false`), status 500 e mensagem "Erro ao aprovar cancelamento do TCC". |
| Tenta criar um agendamento para um TCC que não existe. | Tenta criar um agendamento para um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado". |
| Tenta criar um agendamento para um TCC que já possui um agendamento. | Tenta criar um agendamento para um TCC que já possui um agendamento. | Retorna falha (`IsSuccess = false`), status 409 e mensagem "TCC já possui agendamento de defesa". |
| Cria um agendamento de defesa para um TCC. | Cria um agendamento de defesa para um TCC. | Retorna sucesso (`IsSuccess = true`), a operação é realizada com sucesso, e o TCC é atualizado com as informações do agendamento. |
| Ocorre um erro ao atualizar o TCC após a criação do agendamento. | Ocorre um erro ao atualizar o TCC após a criação do agendamento. | Retorna falha (`IsSuccess = false`), status 500 e mensagem "Erro ao criar agendamento de defesa do TCC". |
| Um TCC é criado com sucesso. | Um TCC é criado com sucesso. | Retorna sucesso (`IsSuccess = true`). Os métodos `Save` do `tccGateway` e `Send` do `emailGateway` (para estudante e orientador) são chamados uma vez. |
| Tenta criar um TCC, mas o orientador não é encontrado. | Tenta criar um TCC, mas o orientador não é encontrado. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao criar tcc". |
| Tenta editar o agendamento de um TCC que não existe. | Tenta editar o agendamento de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado". |
| Tenta editar um agendamento, mas o TCC ainda não possui um agendamento de defesa. | Tenta editar um agendamento, mas o TCC ainda não possui um agendamento de defesa. | Retorna falha (`IsSuccess = false`), status 409 e mensagem "TCC ainda não possui agendamento de defesa". |
| Edita um agendamento de defesa do TCC com dados válidos. | Edita um agendamento de defesa do TCC com dados válidos. | Retorna sucesso (`IsSuccess = true`), a operação é realizada com sucesso, e o agendamento do TCC é atualizado. |
| Ocorre uma exceção durante a atualização do TCC ao editar o agendamento. | Ocorre uma exceção durante a atualização do TCC ao editar o agendamento. | Retorna falha (`IsSuccess = false`), status 500 e mensagem "Erro ao editar agendamento de defesa do TCC". |
| Filtra TCCs por um determinado usuário e status. | Filtra TCCs por um determinado usuário e status. | Retorna sucesso (`IsSuccess = true`) com uma lista de DTOs de TCCs correspondentes ao filtro, incluindo nomes de estudantes e convites. |
| Busca um cancelamento para um TCC que não existe. | Busca um cancelamento para um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Cancelamento do TCC não encontrado.". |
| Busca um cancelamento para um TCC que existe, mas não possui uma solicitação de cancelamento. | Busca um cancelamento para um TCC que existe, mas não possui uma solicitação de cancelamento. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Cancelamento do TCC não encontrado.". |
| Busca com sucesso as informações de cancelamento de um TCC. | Busca com sucesso as informações de cancelamento de um TCC. | Retorna sucesso (`IsSuccess = true`) com um DTO contendo o título do TCC, nome do estudante, nome do orientador e o motivo do cancelamento. |
| Busca as informações de um TCC que não existe. | Busca as informações de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado.". |
| Busca as informações detalhadas de um TCC existente. | Busca as informações detalhadas de um TCC existente. | Retorna sucesso (`IsSuccess = true`) com um DTO contendo informações completas sobre o TCC, agendamento, estudantes, orientador e membros da banca. |
| Tenta buscar o workflow de um TCC que não existe. | Tenta buscar o workflow de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao buscar workflow". |
| Busca o workflow de um TCC no passo `PROPOSAL_REGISTRATION` (cadastro de estudantes). | Busca o workflow de um TCC no passo `PROPOSAL_REGISTRATION` (cadastro de estudantes). | Retorna sucesso (`IsSuccess = true`) com o DTO do workflow, contendo detalhes das assinaturas, incluindo estudantes e seu status de assinatura. |
| Busca o workflow de um TCC em um passo normal (ex: `DEVELOPMENT_AND_MONITORING`), que envolve documentos com diferentes métodos de assinatura (`ONLY_DOCS` e `NOT_ONLY_DOCS`). | Busca o workflow de um TCC em um passo normal (ex: `DEVELOPMENT_AND_MONITORING`), que envolve documentos com diferentes métodos de assinatura (`ONLY_DOCS` e `NOT_ONLY_DOCS`). | Retorna sucesso (`IsSuccess = true`) com o DTO do workflow, contendo os detalhes das assinaturas para ambos os tipos de documentos, com os usuários e seus respectivos status de assinatura. |
| Tenta vincular usuários da banca a um TCC que não existe. | Tenta vincular usuários da banca a um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado.". |
| Tenta vincular usuários da banca, mas um dos usuários (interno ou externo) não é encontrado. | Tenta vincular usuários da banca, mas um dos usuários (interno ou externo) não é encontrado. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Usuário interno ou externo não encontrado.". |
| Tenta vincular usuários da banca, mas o perfil "BANKING" não é encontrado. | Tenta vincular usuários da banca, mas o perfil "BANKING" não é encontrado. | Lança uma `NullReferenceException`. |
| Vincula com sucesso usuários da banca (internos e externos) a um TCC e envia e-mails. | Vincula com sucesso usuários da banca (internos e externos) a um TCC e envia e-mails. | Retorna sucesso (`IsSuccess = true`), a operação é realizada com sucesso, os usuários são vinculados ao TCC, e e-mails de notificação são enviados para ambos. |
| Tenta solicitar o cancelamento de um TCC que não existe. | Tenta solicitar o cancelamento de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado". |
| Tenta solicitar o cancelamento de um TCC que já possui uma solicitação de cancelamento pendente. | Tenta solicitar o cancelamento de um TCC que já possui uma solicitação de cancelamento pendente. | Retorna falha (`IsSuccess = false`), status 409 e mensagem "TCC já possui solicitação de cancelamento". |
| Ocorre uma exceção durante a atualização do TCC ao solicitar o cancelamento. | Ocorre uma exceção durante a atualização do TCC ao solicitar o cancelamento. | Retorna falha (`IsSuccess = false`), status 500 e mensagem "Erro ao solicitar cancelamento do TCC". |
| Solicita o cancelamento de um TCC com sucesso. | Solicita o cancelamento de um TCC com sucesso. | Retorna sucesso (`IsSuccess = true`), a operação é realizada com sucesso, e o TCC é atualizado com a solicitação de cancelamento. |
| Tenta reenviar e-mails de convite quando não existem convites TCC. | Tenta reenviar e-mails de convite quando não existem convites TCC. | Retorna sucesso (`IsSuccess = true`) e nenhum e-mail é enviado. |
| Reenvia e-mails de convite quando existem convites TCC. | Reenvia e-mails de convite quando existem convites TCC. | Retorna sucesso (`IsSuccess = true`) e e-mails são enviados para todos os convites existentes. |
| Tenta enviar e-mails de agendamento para um TCC que não existe. | Tenta enviar e-mails de agendamento para um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "TCC não encontrado". |
| Tenta enviar e-mails de agendamento para um TCC que não possui um agendamento. | Tenta enviar e-mails de agendamento para um TCC que não possui um agendamento. | Retorna falha (`IsSuccess = false`), status 409 e mensagem "TCC não possui agendamento de defesa". |
| Envia e-mails de agendamento de defesa do TCC para todos os usuários vinculados. | Envia e-mails de agendamento de defesa do TCC para todos os usuários vinculados. | Retorna sucesso (`IsSuccess = true`) e os e-mails são enviados. |
| Ocorre uma exceção durante o envio do e-mail de agendamento. | Ocorre uma exceção durante o envio do e-mail de agendamento. | Retorna falha (`IsSuccess = false`), status 500 e mensagem "Erro ao enviar email de agendamento de defesa do TCC". |
| Tenta verificar um código de convite TCC para um e-mail de usuário que já existe. | Tenta verificar um código de convite TCC para um e-mail de usuário que já existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao verificar código". |
| Tenta verificar um código de convite TCC que é inválido (`IsValidCode = false`). | Tenta verificar um código de convite TCC que é inválido (`IsValidCode = false`). | Retorna falha (`IsSuccess = false`), status 409 e mensagem "Erro ao verificar código". |
| Tenta verificar um código de convite TCC com um código que não corresponde ao código armazenado. | Tenta verificar um código de convite TCC com um código que não corresponde ao código armazenado. | Retorna falha (`IsSuccess = false`), status 409 e mensagem "Erro ao verificar código". |
| Verifica um código de convite TCC válido. | Verifica um código de convite TCC válido. | Retorna sucesso (`IsSuccess = true`), a operação é realizada com sucesso, o `IsValidCode` do convite TCC é definido como `false`, e o convite é atualizado. |
| Reenvia o código de convite para um TCC | Tenta reenviar o código de convite para um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao gerar novo código de acesso". |
| Reenvia o código de convite para um TCC | Tenta reenviar o código de convite para um TCC onde o convite não foi encontrado. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao gerar novo código de acesso". |
| Reenvia o código de convite para um TCC | Reenvia com sucesso o código de convite, gera um novo código, atualiza o convite e envia o e-mail. | Retorna sucesso (`IsSuccess = true`), o código do convite é atualizado, `IsValidCode` se torna `true`, e o método de atualização do TCC e envio de e-mail são chamados. |

### Casos de Uso de Assinatura (Signature Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Tenta baixar um documento de um TCC que não existe. | Tenta baixar um documento de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao realizar download". |
| Baixa um documento que já possui assinaturas. | Baixa um documento que já possui assinaturas. | Retorna sucesso (`IsSuccess = true`) com o nome do arquivo assinado e o conteúdo do arquivo. |
| Baixa um documento que não possui assinaturas (template). | Baixa um documento que não possui assinaturas (template). | Retorna sucesso (`IsSuccess = true`) com o nome do arquivo do template e o conteúdo do arquivo. |
| Não há TCCs em progresso. | Não há TCCs em progresso. | Retorna sucesso (`IsSuccess = true`) com uma lista vazia de assinaturas pendentes. |
| Um TCC possui um passo inválido. | Um TCC possui um passo inválido. | Retorna sucesso (`IsSuccess = true`) com uma lista vazia de assinaturas pendentes (o TCC com passo inválido é ignorado). |
| Existem documentos pendentes de assinatura para um TCC. | Existem documentos pendentes de assinatura para um TCC. | Retorna sucesso (`IsSuccess = true`) com uma lista de assinaturas pendentes, incluindo detalhes dos documentos e dos usuários envolvidos na assinatura. |
| Filtra as assinaturas pendentes por um ID de usuário específico. | Filtra as assinaturas pendentes por um ID de usuário específico. | Retorna sucesso (`IsSuccess = true`) com as assinaturas pendentes relevantes apenas para o usuário especificado. |
| Tenta encontrar um documento de um TCC que não existe. | Tenta encontrar um documento de um TCC que não existe. | Retorna falha (`IsSuccess = true`), status 404 e mensagem "Erro ao realizar download". |
| Encontra a URL de um documento que já foi assinado. | Encontra a URL de um documento que já foi assinado. | Retorna sucesso (`IsSuccess = true`) com a URL do documento assinado. |
| Encontra a URL de um documento que ainda não foi assinado (template). | Encontra a URL de um documento que ainda não foi assinado (template). | Retorna sucesso (`IsSuccess = true`) com a URL do documento template. |
| Não há TCCs para verificar assinaturas pendentes. | Não há TCCs para verificar assinaturas pendentes. | Retorna sucesso (`IsSuccess = true`) e nenhum e-mail é enviado. |
| Um documento com método de assinatura `ONLY_DOCS` está pendente de assinatura. | Um documento com método de assinatura `ONLY_DOCS` está pendente de assinatura. | Retorna sucesso (`IsSuccess = true`) e um e-mail de notificação é enviado para o usuário. |
| Um documento compartilhado com método de assinatura `ONLY_DOCS` está pendente de assinatura. | Um documento compartilhado com método de assinatura `ONLY_DOCS` está pendente de assinatura. | Retorna sucesso (`IsSuccess = true`) e um e-mail de notificação é enviado para o usuário correto. |
| Tenta assinar um documento com um arquivo inválido (ex: vazio). | Tenta assinar um documento com um arquivo inválido (ex: vazio). | Retorna falha (`IsSuccess = false`) e status 409. |
| Tenta assinar um documento que o usuário já assinou. | Tenta assinar um documento que o usuário já assinou. | Retorna falha (`IsSuccess = false`) e status 409. |
| Assina um documento e todas as assinaturas pendentes para aquele passo são concluídas. | Assina um documento e todas as assinaturas pendentes para aquele passo são concluídas. | Retorna sucesso (`IsSuccess = true`) e o documento é enviado. O passo do TCC é movido para o próximo, se aplicável. |
| Baixa todos os documentos | Tenta baixar documentos de um TCC que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao carregar arquivos". |
| Baixa todos os documentos | Tenta baixar documentos de um TCC, mas o arquivo ZIP retornado está vazio. | Retorna falha (`IsSuccess = false`), status 404 e mensagem "Erro ao carregar arquivos". |
| Baixa todos os documentos | Baixa com sucesso todos os documentos de um TCC, retornando um arquivo ZIP válido. | Retorna sucesso (`IsSuccess = true`), com o nome da pasta e os bytes do arquivo ZIP. |

### Casos de Uso de Código de Acesso (Access Code Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Cria um novo código de acesso. | Cria um novo código de acesso. | Retorna sucesso (`IsSuccess = true`) com um código de acesso válido (6 caracteres, ativo, não usado para atualização de senha) e com data de expiração no futuro. |
| Tenta reenviar um código de acesso para um usuário que não existe. | Tenta reenviar um código de acesso para um usuário que não existe. | Retorna falha (`IsSuccess = false`), status 404 e mensagem de erro. |
| O envio do e-mail do código de acesso falha. | O envio do e-mail do código de acesso falha. | Retorna falha (`IsSuccess = false`) com a mensagem e status do erro de envio de e-mail. |
| Reenvia um código de acesso com sucesso. | Reenvia um código de acesso com sucesso. | Retorna sucesso (`IsSuccess = true`), o código de acesso do usuário é atualizado (ativo, não usado para atualização de senha, nova data de expiração) e o e-mail é enviado. |
| Tenta verificar um código de acesso para um usuário que não existe. | Tenta verificar um código de acesso para um usuário que não existe. | Retorna falha (`IsSuccess = false`), status 404. |
| Tenta verificar um código de acesso que não está ativo (já foi validado). | Tenta verificar um código de acesso que não está ativo (já foi validado). | Retorna falha (`IsSuccess = false`), status 409 e mensagem indicando que o código já foi validado. |
| Tenta verificar um código de acesso que não corresponde ao código armazenado. | Tenta verificar um código de acesso que não corresponde ao código armazenado. | Retorna falha (`IsSuccess = false`), status 409 e mensagem de erro. |
| Tenta verificar um código de acesso que está expirado. | Tenta verificar um código de acesso que está expirado. | Retorna falha (`IsSuccess = false`), status 409 e mensagem indicando que o código expirou. |
| Verifica um código de acesso válido. | Verifica um código de acesso válido. | Retorna sucesso (`IsSuccess = true`), e o código de acesso do usuário é desativado. |

### Casos de Uso de Autenticação (Auth Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Tenta fazer login com um usuário que não existe. | Tenta fazer login com um usuário que não existe. | Retorna falha (`IsSuccess = false`) e status 409. |
| Tenta fazer login com um usuário inativo. | Tenta fazer login com um usuário inativo. | Retorna falha (`IsSuccess = false`) e status 409. |
| Tenta fazer login com uma senha inválida para um usuário ativo. | Tenta fazer login com uma senha inválida para um usuário ativo. | Retorna falha (`IsSuccess = false`) e status 409. |
| Tenta fazer login com uma senha inválida para um usuário em primeiro acesso. | Tenta fazer login com uma senha inválida para um usuário em primeiro acesso. | Retorna falha (`IsSuccess = false`) e status 409. |
| Tenta fazer login, mas a criação do token falha. | Tenta fazer login, mas a criação do token falha. | Retorna falha (`IsSuccess = false`) e status 409. |
| Faz login com sucesso para um usuário ativo. | Faz login com sucesso para um usuário ativo. | Retorna sucesso (`IsSuccess = true`) com um token de acesso válido. |
| Faz login com sucesso para um usuário em primeiro acesso. | Faz login com sucesso para um usuário em primeiro acesso. | Retorna sucesso (`IsSuccess = true`) com um token de acesso válido. |
| Tenta definir uma nova senha quando o usuário ou o convite TCC não são encontrados. | Tenta definir uma nova senha quando o usuário ou o convite TCC não são encontrados. | Retorna falha (`IsSuccess = false`) e status 404. |
| Tenta definir uma nova senha quando os dados do convite TCC são inválidos (e-mail não corresponde, código errado, código já validado). | Tenta definir uma nova senha quando os dados do convite TCC são inválidos (e-mail não corresponde, código errado, código já validado). | Retorna falha (`IsSuccess = false`) e status 409. |
| Ocorre um erro ao enviar o e-mail após a redefinição da senha. | Ocorre um erro ao enviar o e-mail após a redefinição da senha. | Retorna falha (`IsSuccess = false`) e status 500. |
| Redefine a senha com sucesso e o e-mail de confirmação é enviado. | Redefine a senha com sucesso e o e-mail de confirmação é enviado. | Retorna sucesso (`IsSuccess = true`), a senha do usuário é atualizada, e o status do usuário pode ser alterado para "ACTIVE" se era "PENDING". |
| Tenta atualizar a senha de um usuário que não existe. | Tenta atualizar a senha de um usuário que não existe. | Retorna falha (`IsSuccess = true`) e status 404. |
| Tenta atualizar a senha quando o código de acesso ainda está ativo e não foi validado. | Tenta atualizar a senha quando o código de acesso ainda está ativo e não foi validado. | Retorna falha (`IsSuccess = true`), status 409 e mensagem indicando que o código não foi validado. |
| Tenta atualizar a senha quando o código de acesso está expirado. | Tenta atualizar a senha quando o código de acesso está expirado. | Retorna falha (`IsSuccess = true`), status 409 e mensagem indicando que o código expirou. |
| Tenta atualizar a senha quando o código de acesso já foi utilizado. | Tenta atualizar a senha quando o código de acesso já foi utilizado. | Retorna falha (`IsSuccess = true`), status 409 e mensagem indicando que o código já foi utilizado. |
| Atualiza a senha com sucesso. | Atualiza a senha com sucesso. | Retorna sucesso (`IsSuccess = true`), a senha do usuário é atualizada, o `IsUserUpdatePassword` do código de acesso é definido como `true`, e o status do usuário é alterado para "ACTIVE" se não for "INACTIVE". |
| Atualiza a senha de um usuário inativo. | Atualiza a senha de um usuário inativo. | Retorna sucesso (`IsSuccess = true`), a senha do usuário é atualizada, o `IsUserUpdatePassword` do código de acesso é definido como `true`, e o status do usuário permanece "INACTIVE". |

### Casos de Uso de Home (Home Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Tenta obter informações da página inicial para um usuário nulo. | Tenta obter informações da página inicial para um usuário nulo. | Retorna falha (`IsSuccess = true`), status 404 e mensagem indicando que o usuário não foi encontrado. |
| Tenta obter informações da página inicial para um usuário sem perfis. | Tenta obter informações da página inicial para um usuário sem perfis. | Retorna falha (`IsSuccess = true`), status 404 e mensagem indicando que o usuário não possui perfil. |
| Obtém informações da página inicial como Coordenador ou Supervisor. | Obtém informações da página inicial como Coordenador ou Supervisor. | Retorna sucesso (`IsSuccess = true`) com o número correto de TCCs em progresso e zero assinaturas pendentes (nesse cenário). |
| Obtém informações da página inicial como Orientador ou Membro da Banca. | Obtém informações da página inicial como Orientador ou Membro da Banca. | Retorna sucesso (`IsSuccess = true`) com o número correto de TCCs em progresso e zero assinaturas pendentes (nesse cenário). |
| Obtém informações da página inicial como Estudante. | Obtém informações da página inicial como Estudante. | Retorna sucesso (`IsSuccess = true`) com o número correto de TCCs em progresso e zero assinaturas pendentes (nesse cenário). |

### Casos de Uso de Perfil (Profile Use Cases)

| Teste | Cenário | Resultado Esperado |
| --- | --- | --- |
| Busca todos os perfis existentes. | Busca todos os perfis existentes. | Retorna sucesso (`IsSuccess = true`) com uma lista de DTOs de perfis mapeados corretamente (ID e Role). |
| Não existem perfis. | Não existem perfis. | Retorna sucesso (`IsSuccess = true`) com uma lista vazia de perfis. |