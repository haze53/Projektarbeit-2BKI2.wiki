## Software Architecture

```mermaid
flowchart TD
    subgraph BROWSER["Touchscreen UI - HTML / CSS / JavaScript"]
        U1["Idle / Start Screen"]
        U2["Countdown + Live Preview"]
        U3["Photo Selection"]
        U4["Filters + Decals"]
        U5["QR / Print Screen"]
        U6["Settings Page"]
    end

    subgraph PISW["Raspberry Pi Backend - C++"]
        B1["Session State Machine"]
        B2["Camera Capture"]
        B3["Image Processing"]
        B4["Print Manager + Job Cache"]
        B5["ESP32 Client"]
        B6["Audio Output"]
        B7["Voice Command Listener"]
        B8["Settings Storage"]
        B9["Local Web Server + WebSocket"]
    end

    subgraph SYS["System Services"]
        S1["CUPS"]
        S2["V4L2 / USB Camera Driver"]
        S3["Chromium Kiosk Mode"]
    end

    subgraph ESPFW["ESP32-S3 Firmware - Arduino C++"]
        E1["WiFi Handler"]
        E2["HTTP Server"]
        E3["Photo Storage"]
        E4["Light Controller"]
    end

    BROWSER <-->|HTTP / WebSocket| B9
    B9 <--> B1
    B7 -->|Trigger: Cheese| B1
    B1 --> B2
    B1 --> B6
    B2 --> B3
    B3 --> B4
    B3 --> B5
    B1 --> B8
    B2 -.-> S2
    B4 -.-> S1
    S3 -.-> BROWSER
    B5 <-->|WiFi| E2
    E2 --> E3
    E2 --> E4
    E1 --> E2

    classDef ui fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    classDef app fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff
    classDef sys fill:#2e9e5b,stroke:#14532d,stroke-width:2px,color:#ffffff
    classDef fw fill:#ef6c6c,stroke:#8b1a1a,stroke-width:2px,color:#000000

    class U1,U2,U3,U4,U5,U6 ui
    class B1,B2,B3,B4,B5,B6,B7,B8,B9 app
    class S1,S2,S3 sys
    class E1,E2,E3,E4 fw
```