# 🤝 Contribuindo — iac-cloudfront-s3

## Como contribuir

### 1. Clone o repositório

```bash
git clone https://github.com/{seu-usuario}/iac-cloudfront-s3.git
cd iac-cloudfront-s3
```

### 2. Crie uma branch

```bash
git checkout -b feature/minha-alteracao
```

### 3. Faça suas alterações

- Edite os templates CloudFormation conforme necessário
- Siga as convenções de nomenclatura existentes
- Atualize a documentação se necessário

### 4. Valide os templates

```bash
# Validar cada template alterado
aws cloudformation validate-template \
  --template-body file://templates/cloudfront-spa-dev-v3.yaml \
  --region us-east-1
```

### 5. Teste em DEV

```bash
# Deploy no ambiente de desenvolvimento
aws cloudformation deploy \
  --template-file templates/cloudfront-spa-dev-v3.yaml \
  --stack-name cloudfront-spa-dev-v3-test \
  --region us-east-1
```

### 6. Commit e Push

```bash
git add .
git commit -m "feat: descrição da alteração"
git push origin feature/minha-alteracao
```

### 7. Abra um Pull Request

- Descreva o que foi alterado e por quê
- Inclua evidências de teste (screenshots, outputs)
- Solicite review de pelo menos 1 pessoa

---

## Convenções

### Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

| Prefixo | Uso |
|---------|-----|
| `feat:` | Nova funcionalidade |
| `fix:` | Correção de bug |
| `docs:` | Alteração na documentação |
| `refactor:` | Refatoração sem mudança de comportamento |
| `chore:` | Manutenção (CI, dependências) |
| `security:` | Correção de segurança |

### Exemplos

```
feat: adicionar WAF ao CloudFront de produção
fix: corrigir path pattern no behavior da SPA
docs: atualizar guia de deploy com novo parâmetro
refactor: unificar templates v1 e v3 com conditions
```

### Nomenclatura de recursos CloudFormation

- **Logical IDs:** PascalCase descritivo (ex: `S3SpaV3DevBucket`)
- **Names:** kebab-case com ambiente (ex: `spa-v3-dev-oac`)
- **Stacks:** kebab-case (ex: `cloudfront-spa-dev-v3`)

---

## Checklist de Review

### Para o autor

- [ ] Template validado com `validate-template`
- [ ] Testado em DEV com sucesso
- [ ] Documentação atualizada (se aplicável)
- [ ] CHANGELOG atualizado
- [ ] Sem credenciais ou dados sensíveis no código

### Para o reviewer

- [ ] Nomenclatura segue o padrão
- [ ] Segurança: bucket policies restritivas
- [ ] Sem breaking changes não documentadas
- [ ] Outputs úteis definidos
- [ ] Parâmetros com defaults sensatos

---

## Estrutura dos Templates

Cada template deve seguir esta ordem:

1. `AWSTemplateFormatVersion`
2. `Description`
3. `Parameters`
4. `Resources` (na ordem: S3 → BucketPolicy → OAC → Function → Distribution)
5. `Outputs`

---

## Reportando Problemas

Abra uma issue com:

1. **Ambiente afetado** (DEV/HOMOLOG/PROD, V1/V3)
2. **Comportamento esperado**
3. **Comportamento atual**
4. **Passos para reproduzir**
5. **Logs/Screenshots** (se disponíveis)
