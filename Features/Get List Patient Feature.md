## Feature - Get List Patient

**Description:** Get List all patients in clinic

**Data Flow**


```mermaid
flowchart TB
  A[Employees] --Request --> B{Check role}
  B --> |Admin| C[Get All list Patient]
  B --> |Employee| D[Get List Patient of Employee]
  B --> |Manager| E[Get List Patient of Branch]

```