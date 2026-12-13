# PHI Shield Data Flow Diagram

## System Overview

```mermaid
flowchart TB
    subgraph Client["Healthcare Application"]
        A[User Input<br/>contains PHI]
        H[Restored Response<br/>contains PHI]
    end

    subgraph PHIShield["PHI Shield Proxy"]
        direction TB
        B[Tokenizer]
        B1[Allowlist Check<br/>143K+ medical terms]
        B2[Identifier Detection<br/>18 HIPAA Safe Harbor types]
        B3[Pseudonymize<br/>Replace PHI with tokens]
        C[Pseudonymized Text<br/>NO PHI present]
        F[Restorer]
        F1[Token Pattern Matching]
        F2[Vault Lookup + Decrypt]
        F3[Replace tokens with PHI]
    end

    subgraph Vault["Encrypted Token Vault"]
        D[(AES-256-GCM<br/>Encrypted Storage)]
        D1[Session-scoped mappings]
        D2[Automatic TTL expiry]
    end

    subgraph LLM["LLM Provider"]
        E[LLM API<br/>OpenAI / Anthropic /<br/>Azure / Vertex AI]
    end

    A -->|HTTPS + TLS| B
    B --> B1
    B1 -->|Safe term passes through| B3
    B1 -->|Unknown term| B2
    B2 -->|PHI detected| B3
    B3 -->|Store mapping| D
    B3 --> C
    C -->|HTTPS + TLS<br/>NO PHI crosses this boundary| E
    E -->|Response with tokens| F
    F --> F1
    F1 --> F2
    F2 -->|Decrypt mapping| D
    F2 --> F3
    F3 -->|HTTPS + TLS| H

    style C fill:#2d5a1b,stroke:#4a9,color:#fff
    style E fill:#8b2500,stroke:#c33,color:#fff
    style D fill:#1a3a5c,stroke:#48a,color:#fff
```

## Key Security Boundaries

```mermaid
flowchart LR
    subgraph TRUSTED["Trusted Boundary — PHI Present"]
        direction TB
        Input[Client Input]
        Tokenizer[Tokenizer]
        Vault[(Encrypted Vault)]
        Restorer[Restorer]
        Output[Client Output]
    end

    subgraph UNTRUSTED["Untrusted Boundary — NO PHI"]
        LLM[LLM Provider]
    end

    Input --> Tokenizer
    Tokenizer -->|store encrypted| Vault
    Tokenizer -->|pseudonymized only| LLM
    LLM -->|tokens only| Restorer
    Vault -->|decrypt| Restorer
    Restorer --> Output

    style TRUSTED fill:#1a3a1a,stroke:#4a4,color:#fff
    style UNTRUSTED fill:#3a1a1a,stroke:#a44,color:#fff
```

## Token Lifecycle

```mermaid
sequenceDiagram
    participant App as Healthcare App
    participant Proxy as PHI Shield
    participant Vault as Encrypted Vault
    participant LLM as LLM Provider

    App->>Proxy: "Patient John Smith, SSN 123-45-6789"
    activate Proxy

    Note over Proxy: Allowlist check: "Patient" = safe term
    Note over Proxy: Identifier detection: "John Smith" = NAME
    Note over Proxy: Identifier detection: "123-45-6789" = SSN

    Proxy->>Vault: Store(session, NAME-a1b2c3d4 → "John Smith")
    Proxy->>Vault: Store(session, SSN-e5f6g7h8 → "123-45-6789")
    Note over Vault: AES-256-GCM encrypt each mapping

    Proxy->>LLM: "Patient [NAME-a1b2c3d4], SSN [SSN-e5f6g7h8]"
    Note over LLM: NO PHI received

    LLM->>Proxy: "[NAME-a1b2c3d4] needs follow-up for [SSN-e5f6g7h8]"

    Proxy->>Vault: Lookup(session, NAME-a1b2c3d4)
    Vault->>Proxy: Decrypt → "John Smith"
    Proxy->>Vault: Lookup(session, SSN-e5f6g7h8)
    Vault->>Proxy: Decrypt → "123-45-6789"

    Proxy->>App: "John Smith needs follow-up for 123-45-6789"
    deactivate Proxy

    Note over Vault: After TTL (24h): auto-delete all mappings
```

## Multi-Tenant Isolation

```mermaid
flowchart TB
    subgraph Tenants["Incoming Requests"]
        T1[Tenant A<br/>X-PHI-Shield-Tenant: hospital-a]
        T2[Tenant B<br/>X-PHI-Shield-Tenant: clinic-b]
    end

    subgraph Proxy["PHI Shield"]
        Router[Tenant Router]
    end

    subgraph Vaults["Isolated Vaults"]
        V1[(Vault A<br/>Key: tenant-a-key<br/>Region: us-east)]
        V2[(Vault B<br/>Key: tenant-b-key<br/>Region: eu-west)]
    end

    T1 --> Router
    T2 --> Router
    Router --> V1
    Router --> V2

    style V1 fill:#1a3a5c,stroke:#48a,color:#fff
    style V2 fill:#1a3a5c,stroke:#48a,color:#fff
```
