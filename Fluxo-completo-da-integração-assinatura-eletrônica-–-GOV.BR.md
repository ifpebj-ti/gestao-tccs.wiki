# FLUXO COMPLETO DA INTEGRAÇÃO ASSINATURA ELETRÔNICA – GOV.BR

### 🧭 Etapa 1 – Redirecionar o usuário para o login/autorização do Gov.br

Sua aplicação redireciona o usuário para o seguinte URL:

```bash
https://cas.staging.iti.br/oauth2.0/authorize?response_type=code&client_id=my-client-id-123&redirect_uri=https://meusistema.com/callback&scope=sign

```

O que acontece agora:

1. O usuário será redirecionado para a **página de login do Gov.br**.
2. Após o login, será exibida uma **solicitação de autorização** para que sua aplicação possa:
    - Acessar o certificado digital do usuário;
    - Assinar documentos em nome dele.

---

### 🔐 Etapa 2 – Verificação via código (2FA)

Segundo a documentação:

- **Será enviado um código de autorização via SMS ou aplicativo Gov.br**.
- Esse código é um segundo fator de autenticação (2FA).

⚠️ No **ambiente de homologação (staging)**:

- Você pode **usar o código `12345`** para testes (em vez de um SMS real).

⚠️ No **ambiente de produção**:

- O código **será enviado por notificação do app Gov.br** ou, na ausência do app, **via SMS**.

---

### 🔁 Etapa 3 – Redirecionamento com código de autorização (`code`)

Depois que o usuário:

- Autentica com Gov.br,
- Autoriza sua aplicação,
- E insere o código de verificação (quando necessário),

O servidor do Gov.br redireciona o usuário para sua URL de callback:

```bash
https://meusistema.com/callback?code=ABC123XYZ456&state=opcional

```

📌 Parâmetros importantes:

- `code`: é o **authorization code** (válido por alguns minutos).
- `state`: parâmetro opcional que você pode usar para prevenir CSRF (útil em aplicações web).

---

### 🪪 Etapa 4 – Obter o Access Token (JWT)

Com o `code` em mãos, seu backend deve fazer um POST para:

```bash

https://cas.staging.iti.br/oauth2.0/token

```

Com os dados `application/x-www-form-urlencoded`:

```

code=ABC123XYZ456
&client_id=my-client-id-123
&client_secret=SUA_SENHA_SECRETA
&redirect_uri=https://meusistema.com/callback
&grant_type=authorization_code

```

🔁 Resposta esperada:

```json

{
  "access_token": "eyJhbGciOi...etc",
  "expires_in": 600,
  "token_type": "Bearer"
}

```

Esse `access_token` é usado para fazer a assinatura real.

### **Etapa 5 – Assinar o hash com a chave do usuário (via Gov.br)**

Depois de obter o `access_token`, você deve:

### ✅ **1. Pegar o conteúdo do documento que será assinado**

O conteúdo pode ser, por exemplo, um PDF, um XML, ou até mesmo um texto simples.

### ✅ **2. Gerar o hash SHA-256 do conteúdo**

Esse passo cria um resumo criptográfico único do documento, garantindo integridade.

Exemplo em pseudocódigo:

```

hash = SHA256(documento_em_bytes)

```

### ✅ **3. Codificar o hash em Base64**

O hash gerado no passo anterior deve ser convertido para Base64, que é o formato aceito pela API:

```

hashBase64 = Base64.encode(hash)

```

### ✅ **4. Enviar esse hash para o endpoint de assinatura**

**Requisição:**

```

POST https://assinatura-api.staging.iti.br/externo/v2/assinarPKCS7

```

**Headers:**

```
Authorization: Bearer <access_token>
Content-Type: application/json

```

**Body (JSON):**

```json

{
  "hashBase64": "<SEU_HASH_BASE64_AQUI>"
}

```

---

### 📦 **Resposta esperada**

A API retornará um **pacote PKCS#7**, que contém:

- A **assinatura digital** do hash (`SHA-256 with RSA`);
- O **certificado público do usuário** embutido.

---

### 🔍 Validação do resultado

Você pode validar o pacote PKCS#7 retornado utilizando a ferramenta oficial do ITI:

👉 [**https://verificador.staging.iti.br/**](https://verificador.staging.iti.br/)

Ou no caso via código usando o pacote BouncyCastle.Crypto:

```csharp
static void VerifyAssinatura(byte[] pacoteAssinado)
{
    try
    {
        CmsSignedData signedData = new CmsSignedData(pacoteAssinado);
        
        // Verifica a assinatura
        if (!signedData.VerifySignature())
        {
            throw new Exception("A assinatura não é válida, o conteúdo foi alterado.");
        }

        // Pega o certificado da assinatura
        var certificates = signedData.GetCertificates("Collection");
        X509Certificate cert = certificates[0];
        DateTime now = DateTime.Now;

        // Verifica validade do certificado
        if (!cert.IsValid(now))
        {
            throw new Exception("O certificado está expirado ou inválido.");
        }

        // Verifica o status de revogação
        X509RevocationStatus revocationStatus = cert.CheckRevocationStatus();
        if (revocationStatus == X509RevocationStatus.Revoked)
        {
            throw new Exception("O certificado foi revogado.");
        }

        // Validando assinatura
        foreach (SignerInformation signer in signedData.GetSignerInfos().GetSigners())
        {
            X509Certificate signerCert = signedData.GetCertificates("Collection").Find(signer.SignerID);
            bool isValid = signer.Verify(signerCert.GetPublicKey());
            if (!isValid)
            {
                throw new Exception("A assinatura do assinante não pôde ser validada.");
            }
        }

        Console.WriteLine("Assinatura verificada com sucesso!");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Falha ao verificar assinatura: {ex.Message}");
    }
}

```

Para juntar as assinaturas, podemos fazer dessa forma:

```csharp
using System;
using System.IO;
using Org.BouncyCastle.Cms;
using Org.BouncyCastle.Crypto;
using Org.BouncyCastle.Pkcs;
using Org.BouncyCastle.X509;
using Org.BouncyCastle.Crypto.Operators;

class Program
{
    static void Main(string[] args)
    {
        try
        {
            // Caminho para o arquivo PKCS#7 (assinatura)
            string assinatura1 = "assinatura_usuario_1.p7s";
            string assinatura2 = "assinatura_usuario_2.p7s";

            // Ler os arquivos
            byte[] assinatura1Bytes = File.ReadAllBytes(assinatura1);
            byte[] assinatura2Bytes = File.ReadAllBytes(assinatura2);

            // Concatenar as assinaturas
            byte[] pacoteCompleto = new byte[assinatura1Bytes.Length + assinatura2Bytes.Length];
            assinatura1Bytes.CopyTo(pacoteCompleto, 0);
            assinatura2Bytes.CopyTo(pacoteCompleto, assinatura1Bytes.Length);

        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erro: {ex.Message}");
        }
    }
}

```