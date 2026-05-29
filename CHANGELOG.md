# 📝 Changelog — iac-cloudfront-s3

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).

---

## [1.0.0] - 2025-XX-XX

### Adicionado

- Template CloudFormation para DEV V1 (`cloudfront-spa-dev-v1.yaml`)
- Template CloudFormation para DEV V3 (`cloudfront-spa-dev-v3.yaml`)
- Template CloudFormation para HOMOLOG V1 (`cloudfront-spa-homolog-v1.yaml`)
- Template CloudFormation para HOMOLOG V3 (`cloudfront-spa-homolog-v3.yaml`)
- Template CloudFormation para PROD V1 (`cloudfront-spa-prod-v1.yaml`)
- Template CloudFormation para PROD V3 (`cloudfront-spa-prod-v3.yaml`)
- Origin Access Control (OAC) com SigV4 para todos os ambientes
- CloudFront Functions para rewrite de URI (subpath → raiz do bucket)
- SPA fallback via Custom Error Responses (403/404 → index.html)
- Documentação completa do projeto (`docs/`)
- Script de deploy automatizado (`scripts/deploy.sh`)

### Segurança

- Buckets S3 com acesso privado (sem public access)
- OAC substitui OAI (deprecated) para acesso CloudFront → S3
- PROD com bucket policy restrita a distribution ID específico
- HTTPS obrigatório (redirect-to-https) em todos os behaviors

---

## Formato de Entrada

### Tipos de mudança

- **Adicionado** — para novas funcionalidades
- **Alterado** — para mudanças em funcionalidades existentes
- **Deprecated** — para funcionalidades que serão removidas em breve
- **Removido** — para funcionalidades removidas
- **Corrigido** — para correções de bugs
- **Segurança** — para correções de vulnerabilidades
