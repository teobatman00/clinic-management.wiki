**Description:** Get List Appointment Booking of Clinic

**Flow Chart:**


```mermaid
flowchart TB
  X((Start)) --> A(Employee) -- request --> B{Check Role ?}
  B -- Manager/Employee --> C(Get list appointment booking of branch)
  B -- Admin --> D(Get all appointment booking)
  C --> E(Response data)
  D --> E
  E --> F((End))
```