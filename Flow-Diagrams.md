# Flow Diagrams

These diagrams help visualize the complex interactions between different components of the Keypo system. Use them as reference when implementing specific features or troubleshooting issues.

## Standard Encryption Flow

```mermaid
flowchart LR
    A[Unencrypted Data] --> B[preProcess] --> C[encrypt] --> D[IPFS Storage]
```

## Standard Decryption Flow

```mermaid
flowchart LR
    E[IPFS Storage] --> F[Encrypted Data]
    F --> G[decrypt] --> H[postProcess] --> I[Decrypted Data]
```

## Encrypt for Proxy Execute Flow

```mermaid
flowchart LR
    J[API Key] --> K[preProcess] --> L[encryptForProxy] --> M[IPFS Storage]
```

## Proxy Execute Flow

```mermaid
flowchart LR
    N[IPFS Storage] --> O[Encrypted Data]
    O --> P[proxyExecute] --> Q[API Response]
```