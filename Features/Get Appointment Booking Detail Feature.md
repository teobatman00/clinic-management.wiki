**Description:** Get Appointment Booking Detail Feature

**Flow Chart:**


```mermaid
flowchart TB
  X((Start)) --> A(Employee) -- request --> B{Check Id ?}
  B -- No --> C(Response error)
  B -- Yes --> D(Get Appointment Booking)
  D --> E(Response Data)
  E --> F((End))
  C --> G((End))
```