```mermaid
sequenceDiagram
    actor Passageiro as Usuário (Passageiro)
    actor Motorista as Usuário (Motorista Voluntário)

    participant Frontend as Frontend (HTML/CSS)
    participant Backend as Backend (Python - Flask)
    participant DB as Banco de Dados (MySQL)

    Passageiro->>Frontend: Login
    Frontend->>Backend: POST /login
    Backend->>DB: SELECT usuário
    DB-->>Backend: OK
    Backend-->>Frontend: Sessão criada
    Frontend-->>Passageiro: Acesso liberado
```
