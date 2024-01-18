**Description:** Add new branch information

**Flow Chart:**

```mermaid
flowchart TB
  A((Start)) --> B(Admin) -- request --> C{Check data ?}
  C -->|Yes| D(Save data to database)
  C -->|No| E(Response error)
  E --> F((End))
  D --> G(Response success)
  G --> H((End))

```