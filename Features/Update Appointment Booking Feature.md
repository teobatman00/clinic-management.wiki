**Description:** Update Appointment Booking

**Flow Chart:**


```mermaid
flowchart TB
  X((Start)) --> A(Employee) -- request --> B{Check Data ?}
  B -- No --> C(Response error) --> C1((End))
  B -- Yes --> D{Check Id?}
  D -- No --> E(Response Id not available)
  E --> F((End))
  D -- Yes --> G(Update Appointment Booking)
  G --> H(Response Success)
  H --> I((End))
```