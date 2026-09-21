## Photo Session Flow

```mermaid
flowchart TD
    A([Idle Screen]) --> B{"Trigger"}
    B -->|Touch button| C["10 s countdown + voice prompt"]
    B -->|Voice: Cheese| C
    C --> D["Ring light ON"]
    D --> E["Capture photo"]
    E --> F{"More photos needed?"}
    F -->|Yes| C
    F -->|No| G["Ring light OFF"]
    G --> H["Select best photo"]
    H --> I["Apply filter + decals"]
    I --> J["Preview"]
    J --> K{"User action"}
    K -->|Retake| C
    K -->|QR code| L["Upload to ESP32 + show QR"]
    K -->|Print| M["Send to print queue"]
    L --> N{"Also print?"}
    N -->|Yes| M
    N -->|No| O([Back to Idle])
    M --> O

    classDef terminal fill:#2e9e5b,stroke:#14532d,stroke-width:2px,color:#ffffff
    classDef process fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    classDef decision fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff

    class A,O terminal
    class C,D,E,G,H,I,J,L,M process
    class B,F,K,N decision
```