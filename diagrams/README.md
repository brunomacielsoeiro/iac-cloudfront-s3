# Diagramas — iac-cloudfront-s3

Esta pasta contém diagramas visuais da arquitetura.

## Como gerar diagramas

Você pode usar ferramentas como:

- [draw.io](https://draw.io) — Editor visual gratuito
- [Mermaid](https://mermaid.js.org/) — Diagramas como código (suportado pelo GitHub)
- [Lucidchart](https://www.lucidchart.com/) — Editor profissional

## Diagrama de Arquitetura (renderiza no GitHub)

```mermaid
graph TD
    A[Browser] -->|HTTPS| B[CloudFront Distribution]
    B -->|viewer-request| C[CloudFront Function<br/>URI Rewrite]
    C --> B
    B -->|SigV4 OAC| D[S3 Bucket<br/>Private]
    
    subgraph "Cache Behaviors"
        E["/app/*<br/>→ Rewrite + Origin"]
        F["Default<br/>→ Origin"]
    end
    
    B --> E
    B --> F
    
    subgraph "Error Handling (SPA Fallback)"
        G["403 → /index.html (200)"]
        H["404 → /index.html (200)"]
    end
    
    D -.->|Not Found| G
    D -.->|Forbidden| H
```

## Diagrama de Ambientes

```mermaid
graph LR
    subgraph DEV
        DV1[V1 Distribution]
        DV3[V3 Distribution]
        DS1[S3 V1 DEV]
        DS3[S3 V3 DEV]
        DV1 --> DS1
        DV3 --> DS3
    end
    
    subgraph HOMOLOG
        HV1[V1 Distribution]
        HV3[V3 Distribution]
        HS1[S3 V1 HML]
        HS3[S3 V3 HML]
        HV1 --> HS1
        HV3 --> HS3
    end
    
    subgraph PROD
        PV1[V1 Distribution]
        PV3[V3 Distribution]
        PS1[S3 V1 PROD]
        PS3[S3 V3 PROD]
        PV1 --> PS1
        PV3 --> PS3
    end
    
    DEV -->|Promote| HOMOLOG
    HOMOLOG -->|Approve| PROD
```

## Diagrama de Segurança

```mermaid
graph TB
    subgraph "Camadas de Segurança"
        L1[HTTPS TLS 1.2+]
        L2[CloudFront Edge<br/>HTTP→HTTPS redirect]
        L3[Origin Access Control<br/>SigV4]
        L4[S3 Bucket Policy<br/>Account + Distribution bound]
    end
    
    L1 --> L2
    L2 --> L3
    L3 --> L4
```

## Diagrama de Deploy Pipeline

```mermaid
graph LR
    A[Git Push] --> B[Build]
    B --> C[Upload S3]
    C --> D[Invalidate Cache]
    D --> E[Health Check]
    
    subgraph "Promoção"
        F[DEV] -->|Auto| G[HOMOLOG]
        G -->|Manual| H[PROD]
    end
```
