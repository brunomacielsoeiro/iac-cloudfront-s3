# 🚀 Guia de Deploy — iac-cloudfront-s3

## Pré-requisitos

### Ferramentas

| Ferramenta | Versão mínima | Instalação |
|-----------|---------------|------------|
| AWS CLI | v2.x | [Docs](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |
| Git | 2.x | [Docs](https://git-scm.com/downloads) |

### Permissões IAM necessárias

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudformation:*",
        "s3:CreateBucket",
        "s3:PutBucketPolicy",
        "s3:GetBucketPolicy",
        "s3:DeleteBucket",
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "cloudfront:CreateDistribution",
        "cloudfront:UpdateDistribution",
        "cloudfront:DeleteDistribution",
        "cloudfront:GetDistribution",
        "cloudfront:CreateFunction",
        "cloudfront:UpdateFunction",
        "cloudfront:PublishFunction",
        "cloudfront:DeleteFunction",
        "cloudfront:CreateOriginAccessControl",
        "cloudfront:DeleteOriginAccessControl",
        "cloudfront:CreateInvalidation"
      ],
      "Resource": "*"
    }
  ]
}
```

> ⚠️ Em produção, restrinja os `Resource` aos ARNs específicos.

### Configuração do AWS CLI

```bash
aws configure
# AWS Access Key ID: ********
# AWS Secret Access Key: ********
# Default region name: us-east-1
# Default output format: json
```

---

## Deploy da Infraestrutura (CloudFormation)

### 1. Validar o template

```bash
aws cloudformation validate-template \
  --template-body file://templates/cloudfront-spa-dev-v3.yaml \
  --region us-east-1
```

### 2. Criar a stack (primeiro deploy)

```bash
# DEV V3
aws cloudformation create-stack \
  --stack-name cloudfront-spa-dev-v3 \
  --template-body file://templates/cloudfront-spa-dev-v3.yaml \
  --parameter-overrides BucketName={org}-spa-fe-v3-dev-{account-id} \
  --region us-east-1

# HOMOLOG V3
aws cloudformation create-stack \
  --stack-name cloudfront-spa-homolog-v3 \
  --template-body file://templates/cloudfront-spa-homolog-v3.yaml \
  --parameter-overrides BucketName={org}-spa-fe-v3-homolog-{account-id} \
  --region us-east-1

# PROD V3
aws cloudformation create-stack \
  --stack-name cloudfront-spa-prod-v3 \
  --template-body file://templates/cloudfront-spa-prod-v3.yaml \
  --parameter-overrides BucketName={org}-spa-fe-v3-prod-{account-id}-{region} \
  --region us-east-1
```

### 3. Atualizar a stack (deploys subsequentes)

```bash
aws cloudformation deploy \
  --template-file templates/cloudfront-spa-dev-v3.yaml \
  --stack-name cloudfront-spa-dev-v3 \
  --parameter-overrides BucketName={org}-spa-fe-v3-dev-{account-id} \
  --no-fail-on-empty-changeset \
  --region us-east-1
```

### 4. Verificar status

```bash
aws cloudformation describe-stacks \
  --stack-name cloudfront-spa-dev-v3 \
  --query "Stacks[0].StackStatus" \
  --region us-east-1
```

### 5. Obter outputs (URL do CloudFront)

```bash
aws cloudformation describe-stacks \
  --stack-name cloudfront-spa-dev-v3 \
  --query "Stacks[0].Outputs" \
  --output table \
  --region us-east-1
```

---

## Deploy do Frontend (Upload de Assets)

### 1. Build da aplicação

```bash
# No diretório do projeto frontend
npm run build
# ou
yarn build
```

### 2. Upload para S3

```bash
# Sync dos arquivos buildados para o bucket
aws s3 sync ./dist/ s3://{bucket-name}/ \
  --delete \
  --region us-east-1

# Com content-type correto para arquivos comprimidos
aws s3 sync ./dist/ s3://{bucket-name}/ \
  --delete \
  --content-encoding gzip \
  --exclude "*" \
  --include "*.gz" \
  --region us-east-1
```

### 3. Invalidar cache do CloudFront

```bash
aws cloudfront create-invalidation \
  --distribution-id {distribution-id} \
  --paths "/app/*" "/*"
```

### 4. Verificar a invalidação

```bash
aws cloudfront get-invalidation \
  --distribution-id {distribution-id} \
  --id {invalidation-id}
```

---

## Pipeline de Deploy (Sugestão)

### Fluxo recomendado

```
┌──────────┐    ┌──────────┐    ┌───────────────┐    ┌──────────┐
│  Build   │ →  │  Upload  │ →  │  Invalidate   │ →  │  Verify  │
│  (CI/CD) │    │  (S3)    │    │  (CloudFront) │    │  (Health)│
└──────────┘    └──────────┘    └───────────────┘    └──────────┘
```

### Promoção entre ambientes

```
DEV → HOMOLOG → PROD
 │       │        │
 │       │        └── Aprovação manual obrigatória
 │       └── Testes de integração passam
 └── Push na branch de desenvolvimento
```

### Script de deploy automatizado

```bash
#!/bin/bash
# deploy.sh - Script de deploy do frontend
# Uso: ./deploy.sh <ambiente> <versao>
# Exemplo: ./deploy.sh dev v3

set -euo pipefail

ENV=${1:-dev}
VERSION=${2:-v3}
BUCKET_NAME="{org}-spa-fe-${VERSION}-${ENV}-{account-id}"
STACK_NAME="cloudfront-spa-${ENV}-${VERSION}"

echo "🚀 Deploying ${VERSION} to ${ENV}..."

# 1. Build
echo "📦 Building..."
npm run build

# 2. Upload
echo "☁️  Uploading to S3..."
aws s3 sync ./dist/ "s3://${BUCKET_NAME}/" --delete --region us-east-1

# 3. Get Distribution ID
DIST_ID=$(aws cloudformation describe-stacks \
  --stack-name "${STACK_NAME}" \
  --query "Stacks[0].Outputs[?OutputKey=='CloudFrontDistributionId'].OutputValue" \
  --output text \
  --region us-east-1)

# 4. Invalidate
echo "🔄 Invalidating cache..."
aws cloudfront create-invalidation \
  --distribution-id "${DIST_ID}" \
  --paths "/*"

echo "✅ Deploy complete!"
echo "🌐 URL: https://$(aws cloudformation describe-stacks \
  --stack-name "${STACK_NAME}" \
  --query "Stacks[0].Outputs[?OutputKey=='CloudFrontDomainName'].OutputValue" \
  --output text \
  --region us-east-1)/app"
```

---

## Rollback

### Rollback de infraestrutura

```bash
aws cloudformation rollback-stack \
  --stack-name cloudfront-spa-dev-v3 \
  --region us-east-1
```

### Rollback de frontend

```bash
# Opção 1: Re-deploy da versão anterior
aws s3 sync s3://{bucket-backup}/ s3://{bucket-name}/ --delete

# Opção 2: Usar versionamento do S3 (se habilitado)
# Restaurar versão anterior dos objetos
```

---

## Checklist de Deploy

### Antes do deploy

- [ ] Template validado com `validate-template`
- [ ] Parâmetros corretos para o ambiente
- [ ] Credenciais AWS configuradas para a conta correta
- [ ] Build do frontend sem erros

### Depois do deploy

- [ ] Stack em status `CREATE_COMPLETE` ou `UPDATE_COMPLETE`
- [ ] URL do CloudFront acessível
- [ ] `/app` carrega a aplicação
- [ ] Assets (JS/CSS) carregam corretamente
- [ ] Navegação SPA funciona (deep links)
- [ ] Cache invalidado (se atualização de frontend)
