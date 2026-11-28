# Architecture — `website-to-compute`

```mermaid
flowchart LR
    A[Trigger SGT] --> B[website-to-compute] --> C[GitHub Actions] --> D[14pt PDF & Visual HTML]
    C -. failure .-> E[bot-hub Chief] -. fix .-> F[bot-hub Coder]
```
