**Description:** Delete available invoice by invoice id

**Flow Chart:**

```mermaid
flowchart TB
  A((Start)) --> B(Admin) -- request --> C{Check Id ?}
  C -- No --> D(Response error)
  D --> Z1((End))
  C -- Yes --> E{Check if\n already exists in\n other table?}
  E -- Yes --> F(Response error)
  F --> Z2((End))
  E -- No --> G(Delete data)
  G --> H(Response success)
  H --> Z3((End))
```