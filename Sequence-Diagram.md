## Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI as Touchscreen UI
    participant App as Pi Backend (C++)
    participant Cam as Webcam
    participant ESP as ESP32-S3
    participant Prn as Canon SELPHY

    User->>UI: Touch button or say "Cheese"
    UI->>App: start_session
    App->>UI: Countdown 10 s
    App->>ESP: Light ON
    App->>Cam: Capture photo
    Cam-->>App: Image data
    App->>ESP: Light OFF
    App->>UI: Show photos
    User->>UI: Select photo, filter, decals
    UI->>App: apply_edit
    App->>UI: Preview
    par QR download
        App->>ESP: Upload photo (HTTP POST)
        ESP-->>App: Download URL
        App->>UI: Show QR code
    and Print
        App->>Prn: Print job via CUPS
        Prn-->>User: Printed photo
    end
```