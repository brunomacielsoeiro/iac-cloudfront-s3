# 🏗️ Arquitetura — iac-cloudfront-s3

## Visão Geral dos Componentes

A infraestrutura é composta por 4 recursos AWS principais, provisionados via CloudFormation:

---

## 1. Amazon S3 Bucket

**Propósito:** Armazenar os assets estáticos do frontend (HTML, JS, CSS, imagens).

### Configuração

| Propriedade | Valor | Justificativa |
|-------------|-------|---------------|
| AccessControl | Private | Nenhum acesso público direto |
| Naming | `{org}-spa-fe-{version}-{env}-{account-id}` | Unicidade global |

### Bucket Policy

A policy permite apenas leitura (`s3:GetObject`) pelo CloudFront, usando condições:

- **`AWS:SourceAccount`** — Garante que apenas a conta proprietária pode acessar
- **`AWS:SourceArn`** — Restringe ao distribution ID específico (PROD) ou wildcard (DEV/HOMOLOG)

```yaml
Condition:
  StringEquals:
    AWS:SourceAccount: !Ref AWS::AccountId
  ArnLike:
    AWS:SourceArn: !Sub "arn:aws:cloudfront::${AWS::AccountId}:distribution/*"
```

---

## 2. Origin Access Control (OAC)

**Propósito:** Autenticar requisições do CloudFront ao S3 usando SigV4.

### Por que OAC e não OAI?

| Aspecto | OAI (legado) | OAC (recomendado) |
|---------|--------------|---------------------|
| Protocolo | Assinatura proprietária | SigV4 |
| SSE-KMS | ❌ Não suporta | ✅ Suporta |
| Granularidade | Por distribution | Por origin |
| Status AWS | Deprecated | Recomendado |

### Configuração

```yaml
OriginAccessControlConfig:
  OriginAccessControlOriginType: s3
  SigningBehavior: always        # Sempre assina requisições
  SigningProtocol: sigv4         # Usa AWS Signature V4
```

---

## 3. CloudFront Function

**Propósito:** Reescrever URIs para permitir que a SPA funcione sob um subpath (ex: `/app`).

### Problema resolvido

Os arquivos estão na **raiz** do bucket S3, mas a aplicação é acessada via um subpath. A function faz o mapeamento:

| Requisição do usuário | URI enviada ao S3 |
|----------------------|-------------------|
| `/app` | `/index.html` |
| `/app/` | `/index.html` |
| `/app/assets/main.js` | `/assets/main.js` |
| `/app/static/logo.png` | `/static/logo.png` |

### Código da Function

```javascript
function handler(event) {
  var request = event.request;

  // Rota raiz → index.html
  if (request.uri === '/app' || request.uri === '/app/') {
    request.uri = '/index.html';
    return request;
  }

  // Remove o prefixo /app
  if (request.uri.startsWith('/app/')) {
    request.uri = request.uri.replace('/app', '');
  }

  return request;
}
```

### Características

- **Runtime:** `cloudfront-js-1.0`
- **Evento:** `viewer-request` (executa antes do cache)
- **AutoPublish:** `true` (publica automaticamente ao criar/atualizar)
- **Latência:** < 1ms (executa em edge locations)

---

## 4. CloudFront Distribution

**Propósito:** CDN global para entrega de conteúdo com baixa latência.

### Cache Behaviors

#### Behavior 1: `/app/*` (subpath da SPA)

| Configuração | Valor |
|-------------|-------|
| PathPattern | `app/*` |
| ViewerProtocolPolicy | `redirect-to-https` |
| AllowedMethods | GET, HEAD, OPTIONS |
| Compress | `true` (gzip/brotli) |
| QueryString | `false` (não encaminha) |
| Cookies | `none` (não encaminha) |
| Function | Rewrite (viewer-request) |

#### Behavior Default

| Configuração | Valor |
|-------------|-------|
| ViewerProtocolPolicy | `redirect-to-https` |
| AllowedMethods | GET, HEAD |
| QueryString | `false` |
| Cookies | `none` |

### Custom Error Responses (SPA Fallback)

Para suportar client-side routing (React Router, Vue Router, etc.):

| Erro S3 | Resposta ao usuário | Página |
|---------|--------------------|----|
| 403 (Forbidden) | 200 OK | `/index.html` |
| 404 (Not Found) | 200 OK | `/index.html` |

> **ErrorCachingMinTTL: 0** — Não cacheia erros, permitindo que novos deploys sejam refletidos imediatamente.

### PriceClass

- **`PriceClass_100`** — Edge locations na América do Norte e Europa
- Custo otimizado para audiência regional

---

## Diagrama de Segurança

```
┌─────────────┐     HTTPS only      ┌──────────────────┐
│   Browser   │ ──────────────────── │   CloudFront     │
└─────────────┘                      │                  │
                                     │  • TLS 1.2+      │
                                     │  • HTTP→HTTPS    │
                                     └────────┬─────────┘
                                              │ SigV4 (OAC)
                                              ▼
                                     ┌──────────────────┐
                                     │   S3 Bucket      │
                                     │                  │
                                     │  • Private       │
                                     │  • Policy-based  │
                                     │  • Account-bound │
                                     └──────────────────┘
```

### Camadas de segurança

1. **HTTPS obrigatório** — `redirect-to-https` em todos os behaviors
2. **Bucket privado** — Sem acesso público direto
3. **OAC com SigV4** — Autenticação criptográfica entre CloudFront e S3
4. **Account-bound policy** — Bucket só aceita requisições da mesma conta AWS
5. **Distribution-bound (PROD)** — Em produção, apenas o distribution específico tem acesso

---

## Versionamento (V1 vs V3)

| Aspecto | V1 (Legado) | V3 (Atual) |
|---------|-------------|------------|
| Status | Manutenção | Desenvolvimento ativo |
| Bucket | Separado | Separado |
| Distribution | Independente | Independente |
| Subpath | `/app` | `/app` |
| Coexistência | ✅ Sim | ✅ Sim |

Ambas as versões coexistem em paralelo, cada uma com sua própria infraestrutura isolada. Isso permite:
- Migração gradual de usuários
- Rollback instantâneo (apontar DNS para V1)
- Testes A/B entre versões
