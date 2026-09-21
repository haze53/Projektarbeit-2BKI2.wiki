## Network and Communication

```mermaid
flowchart LR
    PI["Raspberry Pi<br/>C++ Backend + Kiosk UI"]
    ESP["ESP32-S3<br/>Web Server"]
    PHONE["Guest Smartphone"]
    QR["QR Code on Screen"]

    PI -->|"HTTP: light on / off"| ESP
    PI -->|"HTTP POST: upload photo"| ESP
    ESP -->|"HTTP GET: download link"| PHONE
    PI -->|generates URL| QR
    PHONE -.->|scans| QR

    classDef node fill:#4a90e2,stroke:#1a3f75,stroke-width:2px,color:#ffffff
    classDef ext fill:#ffd54f,stroke:#7a5b00,stroke-width:2px,color:#000000
    class PI,ESP node
    class PHONE,QR ext
```