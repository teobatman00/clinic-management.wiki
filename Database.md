```mermaid
---
title: Clinic Database
---

erDiagram
    EMPLOYEES ||--o{ EMPLOYEE_ROLE: has_many
		EMPLOYEES ||--o{ BOOKINGS: has_many
		EMPLOYEES ||--o{ INVOICE_SERVICES: has_many
    EMPLOYEES ||--o{ INVOICES: has_many
		EMPLOYEES {
			increment id PK
			string(255) first_name 
			string(255) last_name
			string(10)  phone_number
			string(255) email "Unique"
			string(255) password 
			string(255) avatar
			string(255) address
			int province_id FK
			int branch_id FK
			int department_id FK
		}

		EMPLOYEE_ROLE {
			increment id PK
			int employee_id FK
			int role_id FK
		}

		ROLES || --o{ EMPLOYEE_ROLE: has_many
		ROLES {
			increment id PK
			string(255) name
			string(255) description
		}

		BRANCHES ||--o{ EMPLOYEES: has_many
		BRANCHES ||--o{ SERVICE_BRANCH: has_many
		BRANCHES ||--o{ BOOKINGS: has_many
		BRANCHES ||--o{ DEPARTMENT_BRANCH: has_many
		BRANCHES ||--o{ HEATHCARE_PACKAGE_BRANCH: has_many
		BRANCHES {
			increment id PK
			string(255) name
			string(text) description
			string(255) address
			string(10) phone_number
			string(255) email "Unique"
			int province_id FK
		}

		DEPARTMENTS ||--o{ DEPARTMENT_BRANCH: has_many
		DEPARTMENTS ||--o{ EMPLOYEES: has_many
		DEPARTMENTS {
			increment id PK
			string(255) name
			string(255) description
		}

		DEPARTMENT_BRANCH {
			increment id PK
			int department_id FK
			int branch_id FK
		}
		
		PROVINCES ||--o{ BRANCHES: has_many
		PROVINCES ||--o{ PATIENTS: has_many
		PROVINCES ||--o{ EMPLOYEES: has_many
		PROVINCES {
			increment id PK
			string(255) name
			string(255) description
		}

		SERVICES ||--o{ SERVICE_BRANCH: has_many
		SERVICES ||--o{ INVOICE_SERVICES: has_many
		SERVICES{
			increment id PK
			string(255) name
			string(text) description
			decimal price
			string(255) avatar
			datetime created_date
			datetime updated_date
			int heathcare_package_id FK
		}

		SERVICE_BRANCH {
			increment id PK
			int service_id FK
			int branch_id FK
		}
		
		SERVICE_CATEGORIES ||--o{ SERVICES: has_many
		SERVICE_CATEGORIES {
			increment id PK
			string(255) name
			string(255) description
		}
		
		HEALTHCARE_PACKAGES ||--o{ SERVICES: has_many
		HEALTHCARE_PACKAGES ||--o{ HEATHCARE_PACKAGE_BRANCH: has_many
		HEALTHCARE_PACKAGES ||--o{ BOOKINGS: has_many
    HEALTHCARE_PACKAGES ||--o{ INVOICES: has_many
		HEALTHCARE_PACKAGES {
			increment id PK
			string(255) name
			string(text) description
			datetime created_date
			datetime updated_date
		}

		HEATHCARE_PACKAGE_BRANCH {
			increment id PK
			int healthcare_package_id FK
			int branch_id FK
		}
		
		PATIENTS ||--o{ BOOKINGS: has_many
		PATIENTS {
			increment id PK
			string(255) first_name
			string(255) last_name
			string(255) email "Unique"
			datetime birthday
			string(10) phone_number
			string(255) address
			boolean gender
			int province_id FK
		}
		
		BOOKINGS ||--o{ INVOICE_SERVICES: has_many
		BOOKINGS {
			increment id PK
      string(255) first_name 
      string(255) last_name
      string(10) phone_number
      string(255) email
			datetime from_booking_time "Thời gian bắt đầu khám"
			datetime to_booking_time "Thời gian kết thúc khám"
			boolean is_approved
			string(text) note
			datetime created_date
			datetime updated_date
			int healthcare_package_id
			int branch_id FK "Chi nhánh phòng khám yêu cầu"
			int employee_id FK
			int patient_id FK
		}

		INVOICE_SERVICES {
			increment id PK
			int booking_id FK
			int service_id FK
			int quantity
			decimal price 
			decimal total
			string(text) note
			datetime created_date
			datetime updated_date
			int employee_id FK "ID bác sĩ tạo hoá đơn dịch vụ, sẽ get role bác sĩ"
			int invoice_id FK
		}

		INVOICES ||--o{ INVOICE_SERVICES: has_many
		INVOICES {
			increment id PK
			int patient_id FK
			int branch_id FK
      int healthcare_package_id FK
			string(text) conclusion "Kết luận khám"
			string(text) note
			datetime created_date
      int employee_id FK "Nhân viên tạo hoá đơn"
		}
```