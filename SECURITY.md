# 🔒 Segurança — iac-cloudfront-s3

## Modelo de Segurança

### Camadas de proteção

```
┌─────────────────────────────────────────────────────────┐
│ Camada 1: HTTPS (TLS 1.2+)                              │
│   → Criptografia em trânsito                            │
├─────────────────────────────────────────────────────────┤
│ Camada 2: CloudFront (Edge)                              │
│   → Redirect HTTP→HTTPS                                 │
│   → PriceClass limita edge locations                    │
├─────────────────────────────────────────────────────────┤
│ Camada 3: Origin Access Control (OAC)                    │
│   → SigV4 entre CloudFront e S3                         │
│   → Sem acesso direto ao bucket                         │
├─────────────────────────────────────────────────────────┤
│ Camada 4: S3 Bucket Policy                               │
│   → Principal: cloudfront.amazonaws.com                  │
│   → Condition: SourceAccount + SourceArn                │
│   → AccessControl: Private                              │
└─────────────────────────────────────────────────────────┘
```

---

## Controles Implementados

### 1. Acesso ao S3

| Controle | Status | Descrição |
|----------|--------|-----------|
| Public Access Block | ✅ Recomendado | Bloquear todo acesso público |
| Bucket Policy | ✅ Implementado | Apenas CloudFront pode ler |
| ACL | ✅ Private | Sem ACLs públicas |
| OAC | ✅ Implementado | Substitui OAI (deprecated) |

### 2. Transporte

| Controle | Status | Descrição |
|----------|--------|-----------|
| HTTPS obrigatório | ✅ Implementado | `redirect-to-https` |
| TLS mínimo | ⚠️ Default CloudFront | TLSv1.2 (recomendado configurar) |
| HSTS | ❌ Não implementado | Adicionar via Response Headers Policy |

### 3. Acesso à conta

| Controle | Status | Descrição |
|----------|--------|-----------|
| SourceAccount condition | ✅ Implementado | Restringe à conta proprietária |
| SourceArn (PROD) | ✅ Implementado | Distribution ID específico |
| SourceArn (DEV/HML) | ⚠️ Wildcard | Qualquer distribution da conta |

---

## Recomendações de Hardening

### Prioridade Alta

#### 1. Adicionar S3 Public Access Block

```yaml
S3SpaBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: !Ref BucketName
    PublicAccessBlockConfiguration:
      BlockPublicAcls: true
      BlockPublicPolicy: true
      IgnorePublicAcls: true
      RestrictPublicBuckets: true
```

#### 2. Configurar Security Headers

```yaml
SecurityHeadersPolicy:
  Type: AWS::CloudFront::ResponseHeadersPolicy
  Properties:
    ResponseHeadersPolicyConfig:
      Name: spa-security-headers
      SecurityHeadersConfig:
        StrictTransportSecurity:
          AccessControlMaxAgeSec: 31536000
          IncludeSubdomains: true
          Override: true
          Preload: true
        ContentTypeOptions:
          Override: true
        FrameOptions:
          FrameOption: DENY
          Override: true
        XSSProtection:
          ModeBlock: true
          Override: true
          Protection: true
        ContentSecurityPolicy:
          ContentSecurityPolicy: "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'"
          Override: true
```

#### 3. Restringir SourceArn em DEV/HOMOLOG

Substituir wildcard por distribution ID específico (como em PROD):

```yaml
# Antes (DEV/HOMOLOG - menos seguro)
ArnLike:
  AWS:SourceArn: !Sub "arn:aws:cloudfront::${AWS::AccountId}:distribution/*"

# Depois (mais seguro)
ArnLike:
  AWS:SourceArn: !Sub "arn:aws:cloudfront::${AWS::AccountId}:distribution/${CloudFrontDistributionId}"
```

### Prioridade Média

#### 4. Habilitar Logging

```yaml
CloudFrontDistribution:
  Properties:
    DistributionConfig:
      Logging:
        Bucket: !Sub "${LogsBucket}.s3.amazonaws.com"
        Prefix: "cdn-logs/"
        IncludeCookies: false
```

#### 5. Adicionar WAF (Web Application Firewall)

```yaml
WebACL:
  Type: AWS::WAFv2::WebACL
  Properties:
    Name: spa-waf
    Scope: CLOUDFRONT
    DefaultAction:
      Allow: {}
    Rules:
      - Name: RateLimit
        Priority: 1
        Action:
          Block: {}
        Statement:
          RateBasedStatement:
            Limit: 2000
            AggregateKeyType: IP
        VisibilityConfig:
          SampledRequestsEnabled: true
          CloudWatchMetricsEnabled: true
          MetricName: RateLimitRule
```

#### 6. Habilitar Versionamento no S3

```yaml
S3SpaBucket:
  Properties:
    VersioningConfiguration:
      Status: Enabled
```

### Prioridade Baixa

#### 7. Configurar TLS mínimo

```yaml
ViewerCertificate:
  MinimumProtocolVersion: TLSv1.2_2021
  CloudFrontDefaultCertificate: true
```

#### 8. Geo-Restriction (se aplicável)

```yaml
Restrictions:
  GeoRestriction:
    RestrictionType: whitelist
    Locations:
      - BR  # Apenas Brasil (exemplo)
```

---

## Checklist de Segurança para Deploy

### Antes de ir para PROD

- [ ] Bucket policy com distribution ID específico (não wildcard)
- [ ] S3 Public Access Block habilitado
- [ ] HTTPS obrigatório em todos os behaviors
- [ ] OAC configurado (não OAI)
- [ ] Sem credenciais hardcoded nos templates
- [ ] Logging habilitado
- [ ] Security headers configurados

### Revisão periódica

- [ ] Verificar se há distributions não utilizadas
- [ ] Revisar bucket policies
- [ ] Verificar se OAC está atualizado
- [ ] Auditar acessos via CloudTrail
- [ ] Verificar se há buckets públicos acidentalmente

---

## Resposta a Incidentes

### Bucket exposto publicamente

1. Adicionar Public Access Block imediatamente
2. Verificar CloudTrail para acessos não autorizados
3. Rotacionar qualquer credencial que possa ter sido exposta
4. Notificar equipe de segurança

### Distribution comprometida

1. Desabilitar a distribution
2. Verificar CloudFront Functions por código malicioso
3. Verificar bucket por arquivos não autorizados
4. Recriar a stack se necessário

---

## Referências

- [AWS CloudFront Security Best Practices](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/security.html)
- [S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [OAC Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
