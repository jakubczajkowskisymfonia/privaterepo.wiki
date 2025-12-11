Welcome to the privaterepo wiki!
```mermaid
flowchart TD
    A[Start] --> B{User authenticated?}
    B -->|Yes| C[Load dashboard]
    B -->|No| D[Redirect to login]
    C --> E[Call backend API]
    D --> E
    E --> F[Render UI]
    F --> G[End]
