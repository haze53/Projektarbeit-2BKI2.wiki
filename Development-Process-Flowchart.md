## Development Process Flowchart

`## Development Process Flowchart

```mermaid
flowchart TD
    Start([Start]) --> PS[Project Start]
    PS -->|Requirements / Use Cases| HW[Hardware Setup]
    HW -->|Procure / Test / Verify| SW[Software Development]
    SW -->|Branch A| EM[Own Modules]
    SW -->|Branch B| OS[Open-Source Integration]
    EM -->|Develop modules| INT[Integration]
    OS -->|Integrate libraries| INT
    INT -->|Connect / Test| T[Tests]
    T -->|Unit / Integration / User| D{Tests successful?}
    D -->|Yes| DEP[Deployment]
    D -->|No| FIX[Fix Errors]
    FIX -->|Rework| SW
    DEP -->|Production launch| End([End])

    classDef terminal fill:#2e9e5b,stroke:#14532d,stroke-width:2px,color:#ffffff
    classDef process fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    classDef decision fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff
    classDef error fill:#ef6c6c,stroke:#8b1a1a,stroke-width:2px,color:#000000

    class Start,End terminal
    class PS,HW,SW,EM,OS,INT,T,DEP process
    class D decision
    class FIX error
```