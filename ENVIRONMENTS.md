# 🌍 Ambientes — iac-cloudfront-s3

## Visão Geral

A infraestrutura é replicada em 3 ambientes, cada um com 2 versões do frontend rodando em paralelo.

```
┌─────────────────────────────────────────────────────────────────┐
│                        AMBIENTES                                 │
├─────────────────┬─────────────────────┬─────────────────────────┤
│      DEV        │      HOMOLOG        │        PROD             │
├────────┬────────┼──────────┬──────────┼────────────┬────────────┤
│   V1   │   V3   │    V1    │    V3    │     V1     │     V3     │
└────────┴────────┴──────────┴──────────┴────────────┴────────────┘
```

---

## DEV (Desenvolvimento)

**Propósito:** Ambiente para desenvolvimento e testes iniciais.

### V1

| Recurso | Valor |
|---------|-------|
| Template | `cloudfront-spa-dev-v1.yaml` |
| Stack Name | `cloudfront-spa-dev-v1` |
| Bucket (sugestão) | `{org}-spa-fe-v1-dev-{account-id}` |
| CloudFront Function | `spa-v1-rewrite-dev` |
| OAC Name | `spa-v1-oac-dev` |
| Região | `us-east-1` |

### V3

| Recurso | Valor |
|---------|-------|
| Template | `cloudfront-spa-dev-v3.yaml` |
| Stack Name | `cloudfront-spa-dev-v3` |
| Bucket (sugestão) | `{org}-spa-fe-v3-dev-{account-id}` |
| CloudFront Function | `spa-v3-rewrite-dev` |
| OAC Name | `spa-v3-oac-dev` |
| Região | `us-east-1` |

### Características DEV

- Bucket policy com wildcard no distribution ARN (flexível)
- Sem restrições de IP
- Ideal para testes rápidos e iterações

---

## HOMOLOG (Homologação)

**Propósito:** Ambiente para validação antes de produção. Simula condições de PROD.

### V1

| Recurso | Valor |
|---------|-------|
| Template | `cloudfront-spa-homolog-v1.yaml` |
| Stack Name | `cloudfront-spa-homolog-v1` |
| Bucket (sugestão) | `{org}-spa-fe-v1-homolog-{account-id}` |
| CloudFront Function | `spa-v1-rewrite-homolog` |
| OAC Name | `spa-v1-oac-homolog` |
| Região | `us-east-1` |

### V3

| Recurso | Valor |
|---------|-------|
| Template | `cloudfront-spa-homolog-v3.yaml` |
| Stack Name | `cloudfront-spa-homolog-v3` |
| Bucket (sugestão) | `{org}-spa-fe-v3-homolog-{account-id}` |
| CloudFront Function | `spa-v3-rewrite-homolog` |
| OAC Name | `spa-v3-oac-homolog` |
| Região | `us-east-1` |

### Características HOMOLOG

- Bucket policy com wildcard no distribution ARN
- Conta AWS separada de produção
- Usado para testes de aceitação e QA

---

## PROD (Produção)

**Propósito:** Ambiente de produção com acesso dos usuários finais.

### V1

| Recurso | Valor |
|---------|-------|
| Template | `cloudfront-spa-prod-v1.yaml` |
| Stack Name | `cloudfront-spa-prod-v1` |
| Bucket (sugestão) | `{org}-spa-fe-v1-prod-{account-id}-{region}` |
| CloudFront Function | `spa-v1-rewrite-prod` |
| OAC Name | `spa-v1-oac-prod` |
| Região | `us-east-1` |

### V3

| Recurso | Valor |
|---------|-------|
| Template | `cloudfront-spa-prod-v3.yaml` |
| Stack Name | `cloudfront-spa-prod-v3` |
| Bucket (sugestão) | `{org}-spa-fe-v3-prod-{account-id}-{region}` |
| CloudFront Function | `spa-v3-rewrite-prod` |
| OAC Name | `spa-v3-oac-prod` |
| Região | `us-east-1` |

### Características PROD

- ⚠️ **Bucket policy com distribution ID específico** (não wildcard)
- Maior segurança — apenas o distribution autorizado acessa o bucket
- Conta AWS dedicada à produção

---

## Comparação de Segurança entre Ambientes

| Aspecto | DEV | HOMOLOG | PROD |
|---------|-----|---------|------|
| Bucket Policy | Wildcard (`distribution/*`) | Wildcard (`distribution/*`) | Distribution ID específico |
| Conta AWS | Desenvolvimento | Homologação | Produção |
| Acesso | Equipe de dev | QA + Stakeholders | Usuários finais |
| Deploy | Automático (CI) | Semi-automático | Aprovação manual |
| Rollback | Imediato | Imediato | Planejado |

---

## Contas AWS (Sugestão)

| Ambiente | Account ID | Descrição |
|----------|-----------|-----------|
| DEV | `{dev-account-id}` | Conta de desenvolvimento |
| HOMOLOG | `{homolog-account-id}` | Conta de homologação |
| PROD | `{prod-account-id}` | Conta de produção |

> 💡 **Recomendação:** Use AWS Organizations com contas separadas por ambiente para isolamento de blast radius.

---

## Fluxo de Promoção

```
┌──────────┐         ┌──────────────┐         ┌──────────┐
│   DEV    │ ──────► │   HOMOLOG    │ ──────► │   PROD   │
│          │  CI/CD  │              │  Manual  │          │
│  Build + │         │  Testes de   │  Approval│  Deploy  │
│  Deploy  │         │  Aceitação   │         │  Final   │
└──────────┘         └──────────────┘         └──────────┘
     │                      │                       │
     ▼                      ▼                       ▼
  Automático           Automático +            Aprovação +
  (push/merge)         Gate de QA              Gate Manual
```

### Critérios de promoção

| De → Para | Critério |
|-----------|----------|
| DEV → HOMOLOG | Build passa, testes unitários OK |
| HOMOLOG → PROD | Testes de aceitação OK, aprovação do QA |

---

## Nomenclatura dos Recursos

### Padrão de nomes

```
{org}-spa-fe-{versao}-{ambiente}-{account-id}[-{region}]
```

| Componente | Valores | Exemplo |
|-----------|---------|---------|
| `{org}` | Prefixo da organização | `acme` |
| `{versao}` | `v1`, `v3` | `v3` |
| `{ambiente}` | `dev`, `homolog`, `prod` | `prod` |
| `{account-id}` | ID da conta AWS | `123456789012` |
| `{region}` | Região (opcional, PROD) | `us-east-1` |

### Exemplos

```
acme-spa-fe-v3-dev-123456789012
acme-spa-fe-v3-homolog-987654321098
acme-spa-fe-v3-prod-111222333444-us-east-1
```

---

## URLs de Acesso

| Ambiente | URL (CloudFront) |
|----------|-----------------|
| DEV V3 | `https://{dev-v3-distribution}.cloudfront.net/app` |
| HOMOLOG V3 | `https://{homolog-v3-distribution}.cloudfront.net/app` |
| PROD V3 | `https://{prod-v3-distribution}.cloudfront.net/app` |

> 💡 Para usar domínio customizado, configure um CNAME + certificado ACM na distribution.
