## Hardware Architecture

```mermaid
flowchart LR
    subgraph UI["User Interface"]
        TS["Touchscreen"]
        MIC["Microphone"]
        SPK["Speaker"]
    end

    subgraph PI["Raspberry Pi 4/5 - 8 GB"]
        RPI["Main Controller"]
    end

    subgraph ESP["ESP32-S3 DevKit"]
        ESPC["Web Server + Light Control"]
        SD["Photo Storage"]
    end

    CAM["Logitech USB Webcam"]
    PRN["Canon SELPHY CP1500"]
    LED["Ring Light"]
    FAN["Cooling Fan"]
    PSU["Power Supply Unit"]

    TS <-->|HDMI + USB touch| RPI
    MIC -->|USB| RPI
    RPI -->|Audio out| SPK
    CAM -->|USB| RPI
    RPI -->|USB| PRN
    RPI <-->|WiFi| ESPC
    ESPC --- SD
    ESPC -->|PWM via MOSFET| LED
    PSU -.-> RPI
    PSU -.-> ESPC
    PSU -.-> FAN
    PSU -.-> PRN

    classDef input fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    classDef controller fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff
    classDef output fill:#2e9e5b,stroke:#14532d,stroke-width:2px,color:#ffffff
    classDef power fill:#ef6c6c,stroke:#8b1a1a,stroke-width:2px,color:#000000

    class MIC,CAM,TS input
    class RPI,ESPC,SD controller
    class SPK,PRN,LED,FAN output
    class PSU power
```