**Description:** Update available patient from patient id

**Flow Chart:**

```mermaid
flowchart TB
  A((Start)) --> B(Employee) -- request --> C{Check data ?}
  C -- No --> D(Response error)
  D --> E((End))
  C -- Yes --> F{Check Id ?}
  F -- Not Available --> G(Response error) --> H((End))
  F -- Available --> I(Update data) --> J(Response success) --> K((End))
```