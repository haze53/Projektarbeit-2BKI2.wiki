## Development Process Flowchart

```mermaid
flowchart TD
    Start([Start]) --> PS[Projektstart]
    PS -->|Anforderungen/Use Cases| HW[Hardware-Setup]
    HW -->|Beschaffen/Testen/Prüfen| SW[Software-Entwicklung]
    SW -->|Branch A| EM[Eigene Module]
    SW -->|Branch B| OS[Open-Source-Integration]
    EM -->|Module entwickeln| INT[Integration]
    OS -->|Bibliotheken integrieren| INT
    INT -->|Verbinden/Testen| T[Tests]
    T -->|Unit/Integration/User| D{Tests erfolgreich?}
    D -->|Ja| DEP[Deployment]
    D -->|Nein| FIX[Fehler beheben]
    FIX -->|Nacharbeit| SW
    DEP -->|Produktivstart| Ende([Ende])

    style Start fill:#b6f0c8,stroke:#1a7f37
    style Ende fill:#b6f0c8,stroke:#1a7f37
    style D fill:#c9defe,stroke:#3b6fd4
```