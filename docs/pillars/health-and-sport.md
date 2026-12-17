# Health & Sport

```mermaid
flowchart TD
    A[Apple Fitness] --> H[Auto Health Export]
    H -->|HTTP| W[Worker]
    W --> B[Object Storage]
    S[Strava] -->|API| C[Data Ingestion Container]
    B --> C
    C --> D[Personal Data Storage]
    D <--> E[Personal Data MCP]
    E <--> F[ChatGPT]

    style A fill:#64748b,color:#fff
    style S fill:#64748b,color:#fff
    style H fill:#64748b,color:#fff
    style W fill:#d97706,color:#fff
    style B fill:#b45309,color:#fff
    style C fill:#d97706,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#0d9488,color:#fff
    style F fill:#9333ea,color:#fff
```
