## Power Distribution

```mermaid
flowchart TD
    MAINS["Mains 230 V"] --> PSU["Internal Power Supply"]
    PSU --> R5["5 V Rail"]
    PSU --> PRNPWR["Printer Power - 24 V adapter or socket"]

    R5 --> RPI["Raspberry Pi"]
    R5 --> ESP["ESP32-S3"]
    R5 --> TS["Touchscreen"]
    R5 --> LED["Ring Light"]
    R5 --> FAN["Fan"]
    R5 --> SPK["Speaker Amplifier"]
    PRNPWR --> PRN["Canon SELPHY CP1500"]

    classDef power fill:#ef6c6c,stroke:#8b1a1a,stroke-width:2px,color:#000000
    classDef load fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    class MAINS,PSU,R5,PRNPWR power
    class RPI,ESP,TS,LED,FAN,SPK,PRN load
```