**Description:** Get List all patients in clinic

**Flow Chart:**


```mermaid
flowchart TB
  A([Employee]) -- request --> B{Check role}
  B --> |Admin| C[Get All list Patient]
  B --> |Employee| D[Get List Patient of Employee]
  B --> |Manager| E[Get List Patient of Branch]
  C --> F([End])
  D --> F([End])
  E --> F([End])

```