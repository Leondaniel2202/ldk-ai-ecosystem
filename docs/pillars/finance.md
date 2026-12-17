# Finance

```mermaid
flowchart TD
    A[Financial Data Sources] -->|Files| B[Object Storage]
    A -->|API| C[Data Ingestion Container]
    B --> C
    C --> D[Personal Data Storage]
    D <--> E[Personal Data MCP]
    E <--> F[ChatGPT]

    style A fill:#64748b,color:#fff
    style B fill:#b45309,color:#fff
    style C fill:#d97706,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#0d9488,color:#fff
    style F fill:#9333ea,color:#fff
```
