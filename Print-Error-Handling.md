## Print Error Handling

```mermaid
flowchart TD
    A["Print requested"] --> B["Save photo + job to cache"]
    B --> C{"Printer ready?"}
    C -->|Yes| D["Send job to CUPS"]
    D --> E{"Print successful?"}
    E -->|Yes| F["Remove job from cache"]
    F --> G([Done])
    E -->|No| H
    C -->|"No: paper / ink empty / offline"| H["Show error + voice message<br/>Job stays in cache"]
    H --> I["Check printer status every few seconds"]
    I --> J{"Printer ready again?"}
    J -->|No| I
    J -->|Yes| D

    classDef terminal fill:#2e9e5b,stroke:#14532d,stroke-width:2px,color:#ffffff
    classDef process fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    classDef decision fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff
    classDef error fill:#ef6c6c,stroke:#8b1a1a,stroke-width:2px,color:#000000

    class G terminal
    class A,B,D,F,I process
    class C,E,J decision
    class H error
```