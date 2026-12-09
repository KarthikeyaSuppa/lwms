# LWMS — Logistics Warehouse Management System (`SwiftStore`)

A full-stack enterprise **Logistics Warehouse Management System** built with **Java 21**, **Spring Boot 3.5.5**, **Spring Security**, **Spring Data JPA / MySQL**, and **Thymeleaf**. Designed to manage warehouse inventory, hierarchical storage locations, equipment maintenance schedules, inbound/outbound shipments, suppliers, role-based access control, and operational analytics.

---

## Intent

Developed as a structured enterprise engineering project (`Cognizant` training/mini-project architecture) to model multi-entity warehouse operations end to end—combining relational data integrity, DTO/service/repository layering, BCrypt authentication with role-scoped routes, server-rendered Thymeleaf views, and RESTful JSON endpoints.

---

## Architecture & Workflow

```mermaid
flowchart LR
    UI[Thymeleaf Views + Bootstrap 5.3<br/>& Vanilla JS Fetch] --> SEC[Spring Security Filter Chain<br/>Form Login + BCrypt + RBAC]
    SEC --> MVC[WebController<br/>15 MVC Pages]
    SEC --> API[REST Controllers<br/>Inventory, Shipments, Equipment, Reports...]
    MVC --> SVC[Service Layer + DTO Validation]
    API --> SVC
    SVC --> JPA[Spring Data JPA Repositories]
    JPA --> DB[(MySQL 8.0+ · LWMS_DB)]
```

### Core Modules (`src/main/java/com/lwms/backend/`)

| Package | Highlights |
|---|---|
| `config/` | `SecurityConfig` (BCrypt, `DaoAuthenticationProvider`, role-based route guards), `RoleInitializer` (seeds `Admin`, `Manager`, `Supervisor`, `Inventory Controller`, `Operator`, `Viewer`), `UserInitializer` (idempotent startup user seeding via env vars). |
| `controllers/` | `WebController` (15 Thymeleaf pages) + REST controllers for `Inventory`, `Shipments`, `Equipment`, `Locations`, `Categories`, `Suppliers`, `MaintenanceSchedule`, `Reports`, `User`, and `Role`. |
| `entities/` & `dao/` | JPA entities (`User`, `Role`, `Categories`, `Equipment`, `Inventory`, `Locations`, `MaintenanceSchedule`, `Shipments`, `Suppliers`) with status converters and Spring Data JPA repositories. |
| `dto/` & `services/` | 26 Create/Update/Summary DTOs backed by 11 business services (`InventoryService`, `ShipmentService`, `MaintenanceScheduleService`, `ReportsService`, etc.). |
| `exceptions/` | `GlobalSecurityExceptionHandler`, `SecurityException`, and `SecurityErrorCode`. |
| `resources/` | 15 Thymeleaf HTML templates (`dashboard.html` Operations, `dashboard2.html` Maintenance, CRUD pages), 14 CSS files, 15 modular JS files, and `application.properties`. |

### Role-Based Access Overview

- **Public:** `/login`, `/signup`, `/lwms/register`, `/unauthorized`, static assets (`/css/**`, `/js/**`, `/images/**`)
- **Settings (`/settings`):** `ADMIN`, `MANAGER`
- **Reports (`/reports`):** `ADMIN`, `MANAGER`, `INVENTORY CONTROLLER`
- **Operations Modules (`/inventory`, `/shipments`, `/equipment`, `/locations`, `/categories`, `/suppliers`, `/maintenance-schedule`):** `ADMIN`, `MANAGER`, `SUPERVISOR`, `INVENTORY CONTROLLER`, `OPERATOR`

---

## Requirements & Versions

- **Java:** `21`
- **Spring Boot:** `3.5.5`
- **Build Tool:** Maven Wrapper (`3.3.2` / Apache Maven `3.9.11` included via `mvnw` / `mvnw.cmd`)
- **Database:** MySQL `8.0+` (`mysql-connector-j`)
- **Key Starters (`pom.xml`):**
  `spring-boot-starter-web`, `spring-boot-starter-security`, `spring-boot-starter-data-jpa`, `spring-boot-starter-thymeleaf`, `spring-boot-starter-validation`, `lombok` (optional)
- **Frontend Assets:** Thymeleaf + Bootstrap `5.3.3` + Bootstrap Icons `1.11.3` + jQuery `3.6.0` (CDN)

---

## How to Clone & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/KarthikeyaSuppa/lwms.git
   cd lwms
   ```

2. **Prepare MySQL database (`LWMS_DB`)**
   Create the `LWMS_DB` schema in MySQL 8.0+ on `localhost:3306`.
   > **Important:** `src/main/resources/application.properties` configures `spring.jpa.hibernate.ddl-auto=validate`. Either provision the schema tables beforehand or temporarily set `spring.jpa.hibernate.ddl-auto=update` for initial local table creation.

3. **Configure environment variables**
   ```bash
   # Database credentials (defaults: DB_USERNAME=root, DB_PASSWORD="")
   export DB_USERNAME=your_mysql_user
   export DB_PASSWORD=your_mysql_password

   # Optional startup seeded accounts (defaults: changeme-admin / changeme-manager)
   export LWMS_ADMIN_PASSWORD=your_admin_password
   export LWMS_MANAGER_PASSWORD=your_manager_password
   ```
   *(On Windows PowerShell, use `$env:DB_USERNAME="..."`, etc.)*

4. **Build and run with Maven Wrapper**
   ```bash
   # Windows
   .\mvnw.cmd spring-boot:run

   # macOS / Linux
   ./mvnw spring-boot:run
   ```

5. **Open the application**
   Visit `http://localhost:8050/login` (default seeded accounts: `admin123` / `manager123`).

---

## Version Changes & Evolution

- **`v1.0.0` (Sep 10, 2025):** Initial Spring Security authentication, BCrypt password hashing, role seeding, login/signup, and dashboard foundation.
- **`v1.0.1(dash-set-sup)` (Sep 14, 2025):** Added domain entities (`Categories`, `Equipment`, `Inventory`, `Locations`, `MaintenanceSchedule`, `Shipments`, `Suppliers`), repositories, Operations Dashboard, Settings, and Suppliers modules.
- **`v1.0.2-9(frontend)` & `v2.0.0(Com)` (Sep 15–18, 2025):** Added full MVC pages, REST CRUD APIs, DTOs, Maintenance Dashboard (`dashboard2`), operational reporting endpoints, role-based route enforcement, `GlobalSecurityExceptionHandler`, and `EntityGraph` optimizations.

---

## License

Distributed under the [MIT License](LICENSE).
