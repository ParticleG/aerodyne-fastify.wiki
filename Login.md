## Login states

```mermaid
flowchart
    init([Initializing]) -->|With token| online([Online])
    init -->|Without password| qr[Waiting QR Code]
    init -->|With password| slider[Waiting Slider]
    qr --> online
    slider -->|New device| sms[Waiting SMS Code]
    slider --> online
    sms --> online
```