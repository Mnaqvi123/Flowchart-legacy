
```mermaid
flowchart TD

A[Lamp doesn't work] --> B{Lamp plugged in?}

B -- No --> C[Lamp in plug]

B -- Yes --> D{Bulb burnt out?}

D -- Yes --> E[Replace bulb]

D -- No --> F[Repair lamp]
