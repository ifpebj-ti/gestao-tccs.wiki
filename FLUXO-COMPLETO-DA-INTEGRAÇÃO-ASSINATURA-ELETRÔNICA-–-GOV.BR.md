# teste

# 🔐 Integração com a API de Assinaturas do Gov.br

Este documento descreve o fluxo completo de integração com a API de Assinaturas do Gov.br, desde o redirecionamento para login até a validação da assinatura digital.

## 🧭 Etapa 1 – Redirecionar Usuário para Autorização no Gov.br

Sua aplicação deve redirecionar o usuário para a URL de autorização:

```bash
https://cas.staging.iti.br/oauth2.0/authorize?response_type=code&client_id=<CLIENT_ID>&redirect_uri=<REDIRECT_URI>&scope=sign

```

**Exemplo:**

```bash
https://cas.staging.iti.br/oauth2.0/authorize?response_type=code&client_id=my-client-id-123&redirect_uri=https://meusistema.com/callback&scope=sign

```

### O que acontece:

1. O usuário será redirecionado para a **página de login do Gov.br**.
2. Após o login, verá uma solicitação para autorizar:
    - O acesso ao **certificado digital**.
    - A **assinatura de documentos** em seu nome.

## 🔐 Etapa 2 – Verificação com Segundo Fator (2FA)

Após o login e autorização, será solicitado um código de autenticação:

- **Ambiente de homologação (staging):** usar o código `12345`.
- **Ambiente de produção:** o código será enviado via **app Gov.br** ou **SMS**.

## 🔁 Etapa 3 – Redirecionamento com Authorization Code

Depois da autenticação e autorização, o usuário será redirecionado para sua URL de callback com o parâmetro `code`.

**Exemplo de redirecionamento:**

```perl
https://meusistema.com/callback?code=ABC123XYZ456&state=opcional

```

### Parâmetros:

- `code`: Código temporário para obtenção do token.
- `state`: Parâmetro opcional para prevenir CSRF.

## 🪪 Etapa 4 – Trocar o Code por um Access Token

Realize um `POST` para:

```bash
https://cas.staging.iti.br/oauth2.0/token

```

### Cabeçalho:

```bash
Content-Type: application/x-www-form-urlencoded

```

### Corpo da requisição:

```text
code=ABC123XYZ456
&client_id=my-client-id-123
&client_secret=SUA_SENHA_SECRETA
&redirect_uri=https://meusistema.com/callback
&grant_type=authorization_code

```

### Exemplo de resposta:

```json
{
  "access_token": "eyJhbGciOi...etc",
  "expires_in": 600,
  "token_type": "Bearer"
}

```

## ✍️ Etapa 5 – Assinar Documento com o Certificado do Usuário

### 1. Obter o conteúdo a ser assinado

Pode ser um **PDF**, **XML**, ou qualquer outro tipo de documento.

### 2. Gerar o hash SHA-256

```pseudo
hash = SHA256(documento_em_bytes)

```

### 3. Codificar o hash em Base64

```pseudo
hashBase64 = Base64.encode(hash)

```

### 4. Enviar o hash para a API de assinatura

**URL:**

```bash
POST https://assinatura-api.staging.iti.br/externo/v2/assinarPKCS7

```

**Headers:**

```pgsql
Authorization: Bearer <access_token>
Content-Type: application/json

```

**Body:**

```json
{
  "hashBase64": "<SEU_HASH_BASE64_AQUI>"
}

```

## 📦 Etapa 6 – Resposta com Assinatura Digital

A resposta conterá um pacote **PKCS#7**, incluindo:

- A **assinatura digital** do hash.
- O **certificado público** do usuário.

## 🔍 Etapa 7 – Validação da Assinatura

Você pode usar a [ferramenta oficial de verificação](https://verificador.staging.iti.br/) ou validar via código:

### Exemplo com BouncyCastle (.NET):

```csharp
static void VerifyAssinatura(byte[] pacoteAssinado)
{
    try
    {
        CmsSignedData signedData = new CmsSignedData(pacoteAssinado);

        if (!signedData.VerifySignature())
            throw new Exception("A assinatura não é válida.");

        var certificates = signedData.GetCertificates("Collection");
        X509Certificate cert = certificates[0];

        if (!cert.IsValid(DateTime.Now))
            throw new Exception("Certificado expirado ou inválido.");

        if (cert.CheckRevocationStatus() == X509RevocationStatus.Revoked)
            throw new Exception("Certificado revogado.");

        foreach (SignerInformation signer in signedData.GetSignerInfos().GetSigners())
        {
            X509Certificate signerCert = signedData.GetCertificates("Collection").Find(signer.SignerID);
            if (!signer.Verify(signerCert.GetPublicKey()))
                throw new Exception("A assinatura do assinante não pôde ser validada.");
        }

        Console.WriteLine("Assinatura verificada com sucesso!");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Falha ao verificar assinatura: {ex.Message}");
    }
}

```

## ➕ Etapa Opcional – Juntar Assinaturas PKCS#7

```csharp
using System;
using System.IO;

class Program
{
    static void Main(string[] args)
    {
        try
        {
            byte[] assinatura1 = File.ReadAllBytes("assinatura_usuario_1.p7s");
            byte[] assinatura2 = File.ReadAllBytes("assinatura_usuario_2.p7s");

            byte[] pacoteCompleto = new byte[assinatura1.Length + assinatura2.Length];
            assinatura1.CopyTo(pacoteCompleto, 0);
            assinatura2.CopyTo(pacoteCompleto, assinatura1.Length);

            File.WriteAllBytes("assinaturas_consolidadas.p7s", pacoteCompleto);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erro: {ex.Message}");
        }
    }
}

```