# 🔍 Troubleshooting — iac-cloudfront-s3

## Problemas Comuns e Soluções

---

### 1. Erro 403 — Access Denied

**Sintoma:** Ao acessar a URL do CloudFront, retorna "Access Denied" ou XML de erro do S3.

#### Causas possíveis

| Causa | Verificação | Solução |
|-------|-------------|---------|
| Bucket policy incorreta | `aws s3api get-bucket-policy --bucket {bucket}` | Verificar se o `Principal` é `cloudfront.amazonaws.com` |
| OAC não associado | Console CloudFront → Origins | Associar OAC ao origin |
| Distribution ID errado na policy | Comparar ARN na policy com o distribution real | Atualizar a policy |
| Arquivo não existe no bucket | `aws s3 ls s3://{bucket}/index.html` | Fazer upload do arquivo |

#### Diagnóstico passo a passo

```bash
# 1. Verificar se o arquivo existe
aws s3api head-object --bucket {bucket-name} --key index.html

# 2. Verificar a bucket policy
aws s3api get-bucket-policy --bucket {bucket-name} | python -m json.tool

# 3. Verificar o OAC da distribution
aws cloudfront get-distribution --id {distribution-id} \
  --query "Distribution.DistributionConfig.Origins.Items[0].OriginAccessControlId"

# 4. Verificar se o OAC existe
aws cloudfront get-origin-access-control --id {oac-id}
```

---

### 2. Erro 404 — Página não encontrada (sem fallback SPA)

**Sintoma:** Deep links (ex: `/app/dashboard`) retornam 404 em vez de carregar a SPA.

#### Causas possíveis

| Causa | Solução |
|-------|---------|
| CustomErrorResponses não configurado | Adicionar error responses para 403 e 404 |
| ResponsePagePath incorreto | Deve ser `/index.html` |
| Cache do erro antigo | Invalidar cache |

#### Verificação

```bash
aws cloudfront get-distribution --id {distribution-id} \
  --query "Distribution.DistributionConfig.CustomErrorResponses"
```

#### Configuração correta

```yaml
CustomErrorResponses:
  - ErrorCode: 403
    ResponseCode: 200
    ResponsePagePath: /index.html
    ErrorCachingMinTTL: 0
  - ErrorCode: 404
    ResponseCode: 200
    ResponsePagePath: /index.html
    ErrorCachingMinTTL: 0
```

---

### 3. CloudFront Function não reescreve a URI

**Sintoma:** Acessar `/app` retorna 403 ou arquivo errado.

#### Diagnóstico

```bash
# 1. Verificar se a function está publicada
aws cloudfront list-functions \
  --query "FunctionList.Items[?contains(Name, 'rewrite')]"

# 2. Testar a function
aws cloudfront test-function \
  --name {function-name} \
  --if-match {etag} \
  --event-object '{"version":"1.0","context":{"eventType":"viewer-request"},"viewer":{"ip":"1.2.3.4"},"request":{"method":"GET","uri":"/app/","headers":{},"cookies":{},"querystring":{}}}' \
  --stage LIVE

# 3. Verificar associação no behavior
aws cloudfront get-distribution --id {distribution-id} \
  --query "Distribution.DistributionConfig.CacheBehaviors.Items[0].FunctionAssociations"
```

#### Problemas comuns na function

| Problema | Causa | Solução |
|----------|-------|---------|
| Function não executa | Não está associada ao behavior | Associar via `FunctionAssociations` |
| Rewrite parcial | `replace` só substitui primeira ocorrência | Verificar se URI tem prefixo duplicado |
| Function com erro | Syntax error no código | Verificar logs no CloudWatch |

---

### 4. Assets não carregam (JS/CSS retornam HTML)

**Sintoma:** A página carrega mas fica em branco. No DevTools, os arquivos JS/CSS retornam conteúdo HTML.

#### Causa

O SPA fallback está retornando `index.html` para todos os 404, incluindo assets que realmente não existem no bucket.

#### Solução

1. Verificar se os assets foram uploadados corretamente:
```bash
aws s3 ls s3://{bucket-name}/ --recursive | grep -E "\.(js|css)$"
```

2. Verificar se os nomes dos arquivos no `index.html` correspondem aos do bucket:
```bash
aws s3 cp s3://{bucket-name}/index.html - | grep -oP 'src="[^"]*"'
```

3. Verificar se o build gerou os arquivos com os nomes corretos (hash matching).

---

### 5. CORS Errors

**Sintoma:** Console do browser mostra erros de CORS ao carregar fonts ou fazer requests.

#### Solução

Adicionar headers CORS via CloudFront Response Headers Policy:

```bash
aws cloudfront create-response-headers-policy \
  --response-headers-policy-config '{
    "Name": "spa-cors-policy",
    "CorsConfig": {
      "AccessControlAllowOrigins": {"Items": ["*"], "Quantity": 1},
      "AccessControlAllowHeaders": {"Items": ["*"], "Quantity": 1},
      "AccessControlAllowMethods": {"Items": ["GET", "HEAD"], "Quantity": 2},
      "AccessControlAllowCredentials": false,
      "OriginOverride": true
    }
  }'
```

---

### 6. Deploy do CloudFormation falha

#### CREATE_FAILED

| Erro | Causa | Solução |
|------|-------|---------|
| `BucketAlreadyExists` | Nome do bucket já em uso globalmente | Usar nome único (incluir account-id) |
| `AccessDenied` | Permissões IAM insuficientes | Verificar policy do usuário/role |
| `LimitExceeded` | Limite de distributions atingido | Solicitar aumento de quota |

#### UPDATE_ROLLBACK_FAILED

```bash
# Continuar o rollback
aws cloudformation continue-update-rollback \
  --stack-name {stack-name} \
  --region us-east-1

# Se necessário, pular recursos problemáticos
aws cloudformation continue-update-rollback \
  --stack-name {stack-name} \
  --resources-to-skip "ResourceLogicalId" \
  --region us-east-1
```

---

### 7. Cache não atualiza após deploy

**Sintoma:** Após upload de novos arquivos, a versão antiga continua sendo servida.

#### Checklist

1. **Invalidação criada?**
```bash
aws cloudfront list-invalidations --distribution-id {distribution-id}
```

2. **Invalidação completou?**
```bash
aws cloudfront get-invalidation \
  --distribution-id {distribution-id} \
  --id {invalidation-id} \
  --query "Invalidation.Status"
# Deve retornar "Completed"
```

3. **Path correto na invalidação?**
- Use `/*` para invalidar tudo
- Use `/app/*` para o subpath
- Paths são case-sensitive

4. **Browser cache?**
- Teste em aba anônima
- Force refresh: `Ctrl+Shift+R`
- Verifique headers `Cache-Control` na resposta

---

### 8. Latência alta

#### Diagnóstico

```bash
# Verificar de qual edge location está sendo servido
curl -sI https://{cloudfront-domain}/app/ | grep -i "x-amz-cf-pop"

# Verificar hit/miss do cache
curl -sI https://{cloudfront-domain}/app/index.html | grep -i "x-cache"
# "Hit from cloudfront" = cache hit
# "Miss from cloudfront" = cache miss (foi ao origin)
```

#### Otimizações

| Ação | Impacto |
|------|---------|
| Habilitar compressão | Reduz tamanho dos assets em ~70% |
| Aumentar TTL do cache | Menos requests ao origin |
| Usar `PriceClass_All` | Mais edge locations (maior custo) |
| Pré-aquecer cache | Fazer requests após deploy |

---

## Logs e Debugging

### Habilitar logs do CloudFront (Standard Logging)

```yaml
# Adicionar ao template CloudFormation:
DistributionConfig:
  Logging:
    Bucket: {logs-bucket}.s3.amazonaws.com
    Prefix: cdn-logs/
    IncludeCookies: false
```

### Analisar logs

```bash
# Baixar logs recentes
aws s3 sync s3://{logs-bucket}/cdn-logs/ ./logs/ --region us-east-1

# Buscar erros 5xx
zcat ./logs/*.gz | awk -F'\t' '$9 >= 500' | head -20

# Buscar requests lentas (> 5s)
zcat ./logs/*.gz | awk -F'\t' '$18 > 5.0' | head -20
```

---

## Escalação

| Nível | Quando | Ação |
|-------|--------|------|
| L1 | Cache desatualizado, deploy necessário | Invalidar cache, re-deploy |
| L2 | Erros 5xx, distribution com problemas | Verificar OAC, bucket policy, function |
| L3 | Problemas na conta AWS, limites | Abrir case no AWS Support |
