**Description:** Add Appointment Booking 

**Flow Chart:**


```mermaid
flowchart TB
  X((Start)) --> A(Employee) -- request --> B{Check Data ?}
  B -- No --> B1(Response Error) --> B2((End))
  B -- Yes --> C(Add Appointment Booking)
  C --> D(Response Success) --> D1((End))
```