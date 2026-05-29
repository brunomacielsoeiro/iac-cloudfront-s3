# 🔧 Runbook Operacional — iac-cloudfront-s3

## Operações Rotineiras

---

### 1. Invalidação de Cache

Necessário após cada deploy de frontend para garantir que os usuários recebam a versão mais recente.

```bash
# Invalidar tudo
aws cloudfront create-invalidation \
  --distribution-id {distribution-id} \
  --paths "/*"

# Invalidar apenas o subpath da aplicação
aws cloudfront create-invalidation \
  --distribution-id {distribution-id} \
  --paths "/app/*"

# Invalidar arquivo específico
aws cloudfront create-invalidation \
  --distribution-id {distribution-id} \
  --paths "/app/index.html"
```

**Tempo estimado:** 1-5 minutos para propagação global.

**Custo:** Primeiras 1.000 invalidações/mês são gratuitas. Após isso, $0.005 por path.

---

### 2. Upload de Nova Versão do Frontend

```bash
# 1. Sync dos novos arquivos (assets com cache longo)
aws s3 sync ./dist/ s3://{bucket-name}/ \
  --delete \
  --cache-control "public, max-age=31536000, immutable" \
  --exclude "index.html" \
  --region us-east-1

# 2. Upload do index.html com cache curto
aws s3 cp ./dist/index.html s3://{bucket-name}/index.html \
  --cache-control "public, max-age=0, must-revalidate" \
  --content-type "text/html" \
  --region us-east-1

# 3. Invalidar cache
aws cloudfront create-invalidation \
  --distribution-id {distribution-id} \
  --paths "/app/index.html" "/index.html"
```

> 💡 **Dica:** Assets com hash no nome (ex: `app.a1b2c3.js`) não precisam de invalidação — o novo `index.html` já referencia os novos arquivos.

---

### 3. Verificar Status da Distribution

```bash
# Status geral
aws cloudfront get-distribution \
  --id {distribution-id} \
  --query "Distribution.{Status: Status, DomainName: DomainName, Enabled: DistributionConfig.Enabled}" \
  --output table

# Listar todas as distributions
aws cloudfront list-distributions \
  --query "DistributionList.Items[].{Id: Id, Domain: DomainName, Status: Status, Comment: Comment}" \
  --output table
```

---

### 4. Desabilitar/Habilitar Distribution

```bash
# Obter ETag atual (necessário para update)
ETAG=$(aws cloudfront get-distribution-config \
  --id {distribution-id} \
  --query "ETag" \
  --output text)

# Obter config atual
aws cloudfront get-distribution-config \
  --id {distribution-id} \
  --query "DistributionConfig" > /tmp/dist-config.json

# Editar /tmp/dist-config.json: "Enabled": false

aws cloudfront update-distribution \
  --id {distribution-id} \
  --if-match ${ETAG} \
  --distribution-config file:///tmp/dist-config.json
```

---

### 5. Monitoramento

#### Métricas CloudFront (CloudWatch)

| Métrica | Descrição | Alarme sugerido |
|---------|-----------|-----------------|
| `Requests` | Total de requisições | > 10x média |
| `BytesDownloaded` | Bytes transferidos | > 5x média |
| `4xxErrorRate` | Taxa de erros 4xx | > 5% |
| `5xxErrorRate` | Taxa de erros 5xx | > 1% |
| `TotalErrorRate` | Taxa total de erros | > 5% |

#### Comandos úteis

```bash
# Verificar métricas das últimas 24h
aws cloudwatch get-metric-statistics \
  --namespace AWS/CloudFront \
  --metric-name Requests \
  --dimensions Name=DistributionId,Value={distribution-id} Name=Region,Value=Global \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 3600 \
  --statistics Sum \
  --region us-east-1

# Verificar taxa de erro
aws cloudwatch get-metric-statistics \
  --namespace AWS/CloudFront \
  --metric-name 4xxErrorRate \
  --dimensions Name=DistributionId,Value={distribution-id} Name=Region,Value=Global \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average \
  --region us-east-1
```

---

### 6. Listar Objetos no Bucket

```bash
# Listar todos os arquivos
aws s3 ls s3://{bucket-name}/ --recursive --human-readable

# Contar arquivos
aws s3 ls s3://{bucket-name}/ --recursive | wc -l

# Verificar tamanho total
aws s3 ls s3://{bucket-name}/ --recursive --summarize --human-readable | tail -2
```

---

### 7. Verificar CloudFront Function

```bash
# Listar functions
aws cloudfront list-functions \
  --query "FunctionList.Items[].{Name: Name, Status: Status, Stage: FunctionMetadata.Stage}" \
  --output table

# Testar function (dry-run)
aws cloudfront test-function \
  --name spa-rewrite-dev-v3 \
  --if-match {etag} \
  --event-object '{
    "version": "1.0",
    "context": { "eventType": "viewer-request" },
    "viewer": { "ip": "1.2.3.4" },
    "request": {
      "method": "GET",
      "uri": "/app/assets/main.js",
      "headers": {},
      "cookies": {},
      "querystring": {}
    }
  }' \
  --stage DEVELOPMENT
```

---

## Procedimentos de Emergência

### Aplicação fora do ar (5xx)

1. Verificar status da distribution: `aws cloudfront get-distribution --id {id}`
2. Verificar se o bucket S3 existe e tem os arquivos
3. Verificar a bucket policy (OAC pode ter sido alterado)
4. Verificar logs do CloudFront (se habilitados)

### Cache servindo versão antiga

1. Criar invalidação: `aws cloudfront create-invalidation --distribution-id {id} --paths "/*"`
2. Verificar se o upload ao S3 foi concluído
3. Verificar `ErrorCachingMinTTL` (deve ser 0)

### Acesso negado (403)

1. Verificar bucket policy — OAC está configurado?
2. Verificar se o `SourceArn` na policy corresponde ao distribution
3. Verificar se o OAC está associado ao origin na distribution
4. Testar acesso direto: `aws s3api head-object --bucket {bucket} --key index.html`

---

## Tabela de Referência Rápida

| Ação | Comando |
|------|---------|
| Validar template | `aws cloudformation validate-template --template-body file://{file}` |
| Deploy stack | `aws cloudformation deploy --template-file {file} --stack-name {name}` |
| Status stack | `aws cloudformation describe-stacks --stack-name {name}` |
| Upload frontend | `aws s3 sync ./dist/ s3://{bucket}/` |
| Invalidar cache | `aws cloudfront create-invalidation --distribution-id {id} --paths "/*"` |
| Ver distribution | `aws cloudfront get-distribution --id {id}` |
| Listar arquivos | `aws s3 ls s3://{bucket}/ --recursive` |
| Deletar stack | `aws cloudformation delete-stack --stack-name {name}` |
