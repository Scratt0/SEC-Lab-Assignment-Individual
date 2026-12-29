
# Activity Diagram: User Login Process

```mermaid
flowchart TD
    A([Start]) --> B[Enter username and password]
    B --> C[Validate credentials]
    C --> D{Are credentials valid?}
    D -->|Yes| E[Access dashboard]
    D -->|No| F[Display error message]
    F --> B
    E --> G([End])
```
