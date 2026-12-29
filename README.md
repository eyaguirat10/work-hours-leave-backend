# Work hours and leave management: API

The server behind a platform where employees log their hours and ask for leave, and an administrator manages the team and answers the requests. It handles accounts, projects, tickets and leave, and stores them in MySQL.

![The web client using this API: the week of an employee](docs/screenshots/employee-calendar.png)

Bachelor's final project at FinlogiK, February to June 2024. Built by Eya Guirat with [maissa23-cloud](https://github.com/maissa23-cloud).

**Java 17 · Spring Boot 3 · Spring Security · JWT · Spring Data JPA · MySQL · Maven**

The pages are in their own repository: [work-hours-leave-frontend](https://github.com/eyaguirat10/work-hours-leave-frontend)

## How it fits together

```mermaid
flowchart LR
  a[Angular client] -->|HTTP and JWT| f[JWT filter]
  f --> c[Controllers]
  c --> s[Services]
  s --> r[JPA repositories]
  r --> d[(MySQL)]
```

## Where things are

```
AutoReport-2/src/main/java/com/pfe_app/eya/
├── controller/      REST endpoints
├── service/         business logic (admin, employee, user details)
├── repository/      JPA repositories
├── entities/        User, project, Ticket, Vacation
├── dto/             request and response objects
├── enums/           roles and statuses
├── filters/         JWT request filter
├── configuration/   security and CORS
└── utils/           JWT creation and validation
```

## The data

```mermaid
erDiagram
  USER ||--o{ PROJECT : creates
  USER ||--o{ TICKET : logs
  USER ||--o{ VACATION : requests
  PROJECT ||--o{ TICKET : contains
  USER {
    string name
    string email
    string role "ADMIN or EMPLOYEE"
  }
  PROJECT {
    string name
  }
  TICKET {
    string tname
    float duration
    date date
    string status "ToDo, Doing, Done"
  }
  VACATION {
    string type
    date sd "start"
    date ed "end"
    string status "Pending, Approved, Disapproved"
  }
```

An employee cannot log two tickets with the same name and date.

## Authentication

Send credentials to `POST /authenticate`:

```json
{ "email": "user@example.com", "password": "your-password" }
```

The body returns `userId`, `role` and `name`. The token is in the `Authorization` response header. Send it on every `/api/**` request:

```
Authorization: Bearer <token>
```

Tokens expire after 30 minutes.

## Endpoints

### Administrator: `/api/admin`

| Method | Path | Description |
|---|---|---|
| POST | `/employee` | Create an employee |
| GET | `/employees` | List employees |
| GET | `/employee/{employeeId}` | Get an employee |
| PUT | `/employee/{employeeId}` | Update an employee |
| DELETE | `/employee/{employeeId}` | Delete an employee |
| GET | `/vacations` | List all leave requests |
| GET | `/vacations/{vacationId}/{status}` | `Approve` approves, any other value rejects |

![Leave requests as the administrator sees them](docs/screenshots/admin-leave.png)

### Employee: `/api/employee`

| Method | Path | Description |
|---|---|---|
| GET, PUT | `/{employeeId}` | View or update a profile |
| GET | `/projects` | List projects |
| POST | `/project` | Create a project |
| GET, PUT, DELETE | `/project/{projectId}` | Manage a project |
| POST | `/ticket` | Log a ticket |
| GET | `/ticket/{employeeId}` | List an employee's tickets |
| GET, PUT | `/{employeeId}/ticket/{ticketId}` | View or update a ticket |
| DELETE | `/ticket/{ticketId}` | Delete a ticket |
| POST | `/vacation` | Request leave |
| GET | `/vacation/{employeeId}` | List an employee's requests |
| GET, PUT | `/{employeeId}/vacation/{vacationId}` | View or update a request |
| DELETE | `/vacation/{vacationId}` | Cancel a request |

## Run it

**Requirements:** JDK 17, MySQL, Maven (or the included wrapper).

1. Clone the repository:
   ```bash
   git clone https://github.com/eyaguirat10/work-hours-leave-backend.git
   cd work-hours-leave-backend/AutoReport-2
   ```
2. Create the database:
   ```sql
   CREATE DATABASE db;
   ```
3. Set your MySQL username and password in `src/main/resources/application.properties`. Tables are created automatically.
4. Run:
   ```bash
   sh mvnw spring-boot:run
   ```

The API starts on `http://localhost:8080`.

On first start an administrator account is created for local development: `admin@cgf.com` / `admin`. Change it before using the app anywhere else.

## Scope

This project was built to run locally. It needs further access control and configuration work before any public deployment.
