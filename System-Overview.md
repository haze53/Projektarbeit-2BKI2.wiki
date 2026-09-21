## System Overview

```mermaid
flowchart TD
    subgraph GUEST["Guest"]
        G1["Touch / Voice"]
        G2["Smartphone"]
    end

    subgraph BOX["HSS 2BKI2 Foto Box"]
        subgraph PIB["Raspberry Pi 4/5"]
            UI["Touchscreen UI<br/>HTML / CSS / JS"]
            APP["C++ Backend<br/>State machine, image processing,<br/>print manager, settings"]
            CUPS["CUPS"]
        end
        subgraph ESPB["ESP32-S3"]
            WEB["Web Server + Storage"]
            LIGHT["Light Control"]
        end
        CAM["Webcam"]
        MIC["Microphone"]
        SPK["Speaker"]
        RING["Ring Light"]
        PRN["Canon SELPHY CP1500"]
        PSU["Power Supply"]
        FAN["Fan"]
    end

    G1 --> UI
    G1 -.-> MIC
    MIC -->|USB| APP
    UI <-->|WebSocket| APP
    CAM -->|USB| APP
    APP -->|Audio| SPK
    APP --> CUPS
    CUPS -->|USB| PRN
    APP <-->|WiFi HTTP| WEB
    APP -->|WiFi HTTP| LIGHT
    LIGHT --> RING
    WEB -->|Download link via QR| G2
    PSU -.-> PIB
    PSU -.-> ESPB
    PSU -.-> PRN
    PSU -.-> FAN

    classDef guest fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    classDef ctrl fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff
    classDef dev fill:#2e9e5b,stroke:#14532d,stroke-width:2px,color:#ffffff
    classDef power fill:#ef6c6c,stroke:#8b1a1a,stroke-width:2px,color:#000000

    class G1,G2 guest
    class UI,APP,CUPS,WEB,LIGHT ctrl
    class CAM,MIC,SPK,RING,PRN,FAN dev
    class PSU power
```