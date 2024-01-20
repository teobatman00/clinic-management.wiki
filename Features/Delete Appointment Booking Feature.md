**Description:** Delete Appoint Booking of Clinic

**Flow Chart:**


```mermaid
flowchart TB
  X((Start)) --> A(Employee) -- request --> B{Check Id ?}
  B -- No --> C(Response error)
  B -- Yes --> D(Delete Appointment Booking)
  D --> E(Response success)
  E --> F((End))
  C --> G((End))
```