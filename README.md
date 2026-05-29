# 📊 iac-cloudfront-s3

> 🎓 **Contexto acadêmico**  
> Este projeto foi desenvolvido como atividade prática de estudos sobre DevOps,
> abordando conceitos de automação, integração contínua e entrega contínua,
> com o objetivo de compreender a integração entre desenvolvimento e infraestrutura.
> Estudo de caso: Infraestrutura como Código (IaC) para hospedagem de aplicação SPA via Amazon CloudFront + S3, utilizando AWS CloudFormation com multi-ambiente e multi-versão.

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Ambientes](#ambientes)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Deploy](#deploy)
- [Operações](#operações)
- [Troubleshooting](#troubleshooting)
- [Contribuindo](#contribuindo)

---

## Visão Geral

Este repositório demonstra a implementação de uma infraestrutura CDN completa para servir uma aplicação **Single Page Application (SPA)** — neste caso, um dashboard de vendas — utilizando serviços gerenciados da AWS e boas práticas de IaC.

### O que este projeto demonstra

- Provisionamento de infraestrutura 100% via CloudFormation
- Estratégia multi-ambiente (DEV, HOMOLOG, PROD)
- Coexistência de múltiplas versões em paralelo
- Segurança com OAC (Origin Access Control) e SigV4
- URL rewriting via CloudFront Functions para SPAs em subpath
- SPA fallback com Custom Error Responses

### Principais características

| Recurso | Descrição |
|---------|-----------|
| **S3 Private Bucket** | Armazenamento dos assets estáticos com acesso privado |
| **Origin Access Control (OAC)** | Acesso seguro do CloudFront ao S3 via SigV4 |
| **CloudFront Function** | Rewrite de URI para suportar roteamento SPA sob subpath |
| **SPA Fallback** | Custom Error Responses para redirecionar 403/404 ao `index.html` |
| **Multi-ambiente** | Templates separados para DEV, HOMOLOG e PROD |
| **Multi-versão** | Suporte a V1 (legado) e V3 (atual) em paralelo |

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                        INTERNET                              │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│              Amazon CloudFront Distribution                    │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  CloudFront Function (viewer-request)                    │ │
│  │  /app/* → rewrite para raiz do bucket                   │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  Cache Behaviors:                                             │
│  • /app/* → S3 Origin (com rewrite)                          │
│  • Default → S3 Origin                                       │
│                                                               │
│  Custom Error Responses:                                      │
│  • 403 → /index.html (200)                                   │
│  • 404 → /index.html (200)                                   │
└──────────────────────────┬───────────────────────────────────┘
                           │ OAC (SigV4)
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                    Amazon S3 Bucket                            │
│                    (Private Access)                            │
│                                                               │
│  /index.html                                                  │
│  /assets/                                                     │
│  /*.js, *.css, *.gz                                           │
└──────────────────────────────────────────────────────────────┘
```

### Fluxo de Requisição

1. Usuário acessa `https://<domain>/app`
2. CloudFront recebe a requisição
3. CloudFront Function reescreve `/app/` → `/index.html`
4. CloudFront busca o arquivo no S3 via OAC
5. S3 retorna o conteúdo (acesso autorizado via policy)
6. CloudFront entrega ao usuário com HTTPS

---

## Ambientes

| Ambiente | Versão | Template | Bucket (padrão sugerido) |
|----------|--------|----------|--------------------------|
| **DEV** | V1 | `cloudfront-spa-dev-v1.yaml` | `{org}-spa-fe-v1-dev-{account-id}` |
| **DEV** | V3 | `cloudfront-spa-dev-v3.yaml` | `{org}-spa-fe-v3-dev-{account-id}` |
| **HOMOLOG** | V1 | `cloudfront-spa-homolog-v1.yaml` | `{org}-spa-fe-v1-homolog-{account-id}` |
| **HOMOLOG** | V3 | `cloudfront-spa-homolog-v3.yaml` | `{org}-spa-fe-v3-homolog-{account-id}` |
| **PROD** | V1 | `cloudfront-spa-prod-v1.yaml` | `{org}-spa-fe-v1-prod-{account-id}-{region}` |
| **PROD** | V3 | `cloudfront-spa-prod-v3.yaml` | `{org}-spa-fe-v3-prod-{account-id}-{region}` |

> ⚠️ **Nota:** Substitua `{org}` pelo prefixo da sua organização e `{account-id}` pelo ID da conta AWS.

### Diferenças entre ambientes

- **DEV/HOMOLOG**: Bucket policy com wildcard no distribution ARN (`distribution/*`)
- **PROD**: Bucket policy com distribution ID específico (maior segurança)

---

## Estrutura do Projeto

```
iac-cloudfront-s3/
├── docs/
│   ├── README.md                          ← Este arquivo
│   ├── ARCHITECTURE.md                    ← Detalhes da arquitetura
│   ├── DEPLOY-GUIDE.md                    ← Guia de deploy passo a passo
│   ├── OPERATIONS.md                      ← Runbook operacional
│   ├── TROUBLESHOOTING.md                 ← Resolução de problemas
│   ├── ENVIRONMENTS.md                    ← Detalhes dos ambientes
│   ├── SECURITY.md                        ← Modelo de segurança
│   ├── CHANGELOG.md                       ← Histórico de mudanças
│   ├── CONTRIBUTING.md                    ← Guia de contribuição
│   └── diagrams/
│       └── README.md                      ← Diagramas Mermaid
├── templates/
│   ├── cloudfront-spa-dev-v1.yaml
│   ├── cloudfront-spa-dev-v3.yaml
│   ├── cloudfront-spa-homolog-v1.yaml
│   ├── cloudfront-spa-homolog-v3.yaml
│   ├── cloudfront-spa-prod-v1.yaml
│   └── cloudfront-spa-prod-v3.yaml
├── scripts/
│   └── deploy.sh                          ← Script de deploy automatizado
├── .gitignore
├── LICENSE
└── README.md                              ← Entrada principal do repositório
```

---

## Tecnologias Utilizadas

| Tecnologia | Uso |
|-----------|-----|
| AWS CloudFormation | Provisionamento de infraestrutura (IaC) |
| Amazon CloudFront | CDN para distribuição global |
| Amazon S3 | Armazenamento de assets estáticos |
| CloudFront Functions | URL rewriting em edge locations |
| Origin Access Control | Segurança de acesso ao origin |

---

## Pré-requisitos

- AWS CLI v2 configurado com credenciais válidas
- Permissões IAM para CloudFormation, S3, CloudFront
- Região: `us-east-1` (obrigatório para CloudFront)

---

## Deploy

Consulte o [Guia de Deploy](./DEPLOY-GUIDE.md) para instruções detalhadas.

### Deploy rápido (exemplo DEV V3)

```bash
aws cloudformation deploy \
  --template-file templates/cloudfront-spa-dev-v3.yaml \
  --stack-name cloudfront-spa-dev-v3 \
  --parameter-overrides BucketName={org}-spa-fe-v3-dev-{account-id} \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

---

## Operações

Consulte o [Runbook Operacional](./OPERATIONS.md) para procedimentos de:
- Invalidação de cache
- Upload de novos assets
- Rollback de versão
- Monitoramento

---

## Troubleshooting

Consulte o [Guia de Troubleshooting](./TROUBLESHOOTING.md) para resolução de problemas comuns.

---

## Contribuindo

Consulte o [Guia de Contribuição](./CONTRIBUTING.md).

---

## 📚 Referências

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/)
- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/)
- [CloudFront Functions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-functions.html)
- [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

---

## 📄 Licença

MIT License — veja [LICENSE](../LICENSE).
