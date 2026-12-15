# CampusDesk — Student Support & Ticket Management System

CampusDesk (package `com.edumerge.campuscare`) is a full-stack **Spring Boot 3.3.4** web application for college and university student support operations. Students can submit and track administrative, academic, fee, ID card, and IT requests, support staff can manage and resolve assigned queues with public replies and private internal notes, and administrators can monitor SLA compliance, staff workloads, and analytics.

---

## Tech Stack

- **Backend:** Java 21, Spring Boot 3.3.4 (Spring Web, Spring Data JPA / Hibernate, Spring Security 6, Jakarta Bean Validation)
- **Frontend:** Thymeleaf, Bootstrap 5.3.3, Font Awesome 6.5.1, Chart.js 4.4.2, custom dark navy & amber theme (`src/main/resources/static/css/app.css`)
- **Database:** MySQL 8 (`campuscare_db`, auto-created on startup via `createDatabaseIfNotExist=true`; H2 dependency also included for testing)
- **Build Tool:** Apache Maven 3.9+

---

## Key Features

- **Authentication & Role-Based Access Control (RBAC):**
  - Student self-registration (`/register`) and Spring Security session-based login (`/login`) with BCrypt password hashing.
  - Role-based dashboard redirection for `ROLE_ADMIN`, `ROLE_STAFF`, and `ROLE_STUDENT`.
  - Server-side authorization checks across web routes and REST endpoints.
- **Ticket Lifecycle & Workflow:**
  - Auto-generated human-readable ticket numbers (`CC-YYYY-NNNNN`) and optional file attachments (up to 10 MB).
  - Status workflow: `OPEN` → `IN_PROGRESS` → `WAITING_FOR_STUDENT` → `RESOLVED` → `CLOSED` (with student reopening support for eligible resolved/closed tickets).
  - Mandatory resolution summary before marking a ticket resolved.
  - Full append-only activity audit history (`TicketHistory`).
- **Assignment & Smart Workload Suggestion:**
  - Manual ticket assignment/reassignment by staff and admins.
  - Automatic staff recommendation (`/api/tickets/{id}/suggested-staff`) based on department specialization and fewest open tickets.
- **Public Comments & Internal Notes:**
  - Public replies visible to both students and staff; internal notes visible only to staff and admins.
  - Student replies on `WAITING_FOR_STUDENT` tickets automatically move the ticket back to `IN_PROGRESS`.
- **SLA Tracking & Overdue Detection:**
  - Configurable first-response and resolution targets per priority (`URGENT`, `HIGH`, `MEDIUM`, `LOW`).
  - Automatic SLA status calculation (`ON_TRACK`, `APPROACHING_DEADLINE`, `OVERDUE`, `COMPLETED`) and priority-change deadline recalculation.
- **Dashboards, Analytics & Reporting:**
  - Role-specific dashboards for Students, Staff, and Admins (KPI cards, pending ticket ageing buckets, Chart.js status/category/priority charts, and staff workload table).
  - Date-range filtered reports (`/reports`) and one-click CSV export (`/reports/export/csv`).
- **Administration & Notifications:**
  - Staff directory management (create staff, toggle active/inactive, update department).
  - Settings management for SLA policies, departments, and ticket categories.
  - In-app notification center (`/notifications`) with unread count badge and mark-as-read actions.

---

## Prerequisites

- **Java 21** (JDK 21)
- **Apache Maven 3.9+**
- **MySQL 8** running on `localhost:3306`

---

## Configuration & Environment Variables

Database settings are configured in `src/main/resources/application.properties` using environment variables:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DB_URL` | `jdbc:mysql://localhost:3306/campuscare_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC` | JDBC connection URL |
| `DB_USERNAME` | `root` | MySQL username |
| `DB_PASSWORD` | `1234` *(override via env var)* | MySQL password |

---

## Build & Run

### 1. Build the JAR
```powershell
mvn clean package -DskipTests
```

### 2. Run the Application

**PowerShell:**
```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "<your-mysql-password>"
java -jar target\campuscare-1.0.0.jar
```

**Windows Command Prompt (CMD):**
```bat
set DB_USERNAME=root
set DB_PASSWORD=<your-mysql-password>
java -jar target\campuscare-1.0.0.jar
```

*(Alternatively, run directly with `mvn spring-boot:run`.)*

Once started, open **http://localhost:8080** in your browser.

---

## Demo Accounts (Seed Data)

On first startup against an empty database, `DataLoader` initializes **5 departments**, **6 categories**, **4 SLA policies**, **15 users** (1 Admin, 4 Staff, 10 Students), and **32 sample tickets**:

| Role | Name | Email | Password |
| :--- | :--- | :--- | :--- |
| **Admin** | Dr. Arvind Deshmukh | `admin@campuscare.edu` | `Admin@123` |
| **Staff (Finance)** | Priya Sharma | `staff.finance@campuscare.edu` | `Staff@123` |
| **Staff (Academics)** | Rahul Verma | `staff.academics@campuscare.edu` | `Staff@123` |
| **Staff (Student Affairs)** | Ananya Desai | `staff.affairs@campuscare.edu` | `Staff@123` |
| **Staff (IT)** | Karthik Nair | `staff.it@campuscare.edu` | `Staff@123` |
| **Student** | Aarav Kulkarni | `student.alex@campuscare.edu` | `Student@123` |

*(Additional student demo accounts: `student.sneha@campuscare.edu` through `student.tanvi@campuscare.edu`, all with password `Student@123`.)*

---

## Main Routes & API Endpoints

### Web Routes
- `/login`, `/register`, `/logout` — Authentication & student registration
- `/dashboard`, `/admin/dashboard`, `/staff/dashboard`, `/student/dashboard` — Role dashboards
- `/tickets`, `/tickets/create`, `/tickets/{id}` — Ticket listing, creation, detail, comments, assignment, status/priority/resolve/close/reopen
- `/notifications` — Notification center
- `/profile` — User profile view & update
- `/reports`, `/reports/export/csv` — Analytics reports & CSV export (Admin/Staff)
- `/admin/staff` — Staff management (Admin)
- `/settings` — SLA policies, departments & categories (Admin)

### REST API Endpoints
- `GET /api/tickets`, `GET /api/tickets/{id}`, `POST /api/tickets`
- `POST /api/tickets/{id}/assign`, `GET /api/tickets/{id}/suggested-staff`
- `POST /api/tickets/{id}/status`, `POST /api/tickets/{id}/resolve`, `POST /api/tickets/{id}/close`, `POST /api/tickets/{id}/reopen`
- `GET /api/tickets/{id}/comments`, `POST /api/tickets/{id}/comments`, `GET /api/tickets/{id}/history`
- `GET /api/dashboard/stats`, `GET /api/categories`, `GET /api/staff`, `GET /api/sla/policies`

---

## Project Structure

```text
├── pom.xml
├── srs.txt
├── redesign-srs.md
└── src
    ├── main
    │   ├── java/com/edumerge/campuscare
    │   │   ├── config/        # SecurityConfig, DataLoader
    │   │   ├── controller/    # Web & REST controllers
    │   │   ├── dto/           # Request/response DTOs
    │   │   ├── entity/        # JPA entities & enums
    │   │   ├── exception/     # GlobalExceptionHandler & custom exceptions
    │   │   ├── repository/    # Spring Data JPA repositories
    │   │   ├── service/       # Business logic & SLA services
    │   │   └── util/          # SecurityUtils
    │   └── resources
    │       ├── application.properties
    │       ├── static/css/app.css
    │       ├── static/images/campus-library-bg.jpg
    │       └── templates/     # Thymeleaf views
    └── test/java/com/edumerge/campuscare/CampusCareApplicationTests.java
```

---

## Running Tests

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "<your-mysql-password>"
mvn test
```
