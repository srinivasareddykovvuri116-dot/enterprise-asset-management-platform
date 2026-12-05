# Enterprise Multi-Tenant Asset & Task Management Platform

A full-stack enterprise SaaS-style application for managing organizations, users, projects, tasks, analytics, and audit activity with tenant-aware data isolation and role-based access control.

## Live Demo

| Component | Deployment |
|---|---|
| Frontend | [Vercel – Live Application](https://enterprise-asset-management-platfor.vercel.app) |
| Backend | [Render – Spring Boot API](https://enterprise-asset-management-platform.onrender.com) |
| Database | Neon PostgreSQL |

**Production architecture:** React frontend hosted on Vercel, Spring Boot backend hosted on Render, and PostgreSQL hosted on Neon.

> Note: The Render free-tier service may take additional time to respond when starting after a period of inactivity.

---

## Overview

The platform provides isolated workspaces for multiple organizations. Users operate within their organization's tenant boundary and receive permissions according to their assigned role.

### Key Capabilities

- Organization management
- User management and account activation/suspension
- Multi-tenant data isolation
- Role-based access control (RBAC)
- JWT authentication
- Project management
- Task management
- Task filtering, sorting, and pagination
- Dashboard analytics
- Resource allocation analytics
- Audit logging
- PostgreSQL persistence
- Database versioning with Flyway
- Automated backend testing
- React-based enterprise dashboard
- CI/CD automation
- Cloud deployment

## Architecture

### Production Architecture

The application is deployed using separate frontend, backend, and database services.

```text
                 User / Browser
                       |
                       v
              React + Vite Frontend
                    Vercel
                       |
                  HTTPS / REST
                       |
                       v
              Spring Boot REST API
                     Render
                       |
                 Spring Security
                       |
                 Service Layer
                       |
                 Spring Data JPA
                       |
                       v
               PostgreSQL Database
                      Neon
```

### Backend Architecture

The backend follows a layered architecture:

```text
             REST Controllers
                    |
                    v
               Service Layer
                    |
                    v
             Repository Layer
                    |
                    v
             PostgreSQL Database
```

Security and tenant resolution are integrated into the request-processing flow.

### Local Docker Architecture

Docker Compose is also configured for local containerized development.

```text
       React Frontend Container
                  |
                  v
       Spring Boot Backend Container
                  |
                  v
         PostgreSQL Container
```

## Technology Stack

### Backend

- Java 17
- Spring Boot 4.0.8
- Spring Security
- Spring Data JPA
- Hibernate
- JWT
- PostgreSQL
- Flyway
- Maven
- JUnit 5
- MockMvc

### Frontend

- React 19
- Vite
- React Router
- Redux Toolkit
- Axios
- Tailwind CSS
- Recharts
- Lucide React

### DevOps and Infrastructure

- Git and GitHub
- GitHub Actions
- Docker
- Docker Compose
- Maven Wrapper
- npm
- Vercel
- Render
- Neon PostgreSQL

---

## Core Features

### 1. Authentication and Authorization

- User registration
- User login
- JWT-based authentication
- Password hashing
- Protected API endpoints
- Authentication failure handling
- Token-based access to protected resources

### 2. Multi-Tenancy

Each organization operates within an isolated tenant boundary.

Tenant-aware authorization is implemented in the backend to restrict access to organization-scoped resources.

Tenant isolation applies to:

- Projects
- Tasks
- Users
- Analytics
- Audit logs

### 3. Role-Based Access Control

The application supports three roles:

| Role | Permissions |
|---|---|
| `ORGANIZATION_ADMIN` | Organization-wide administration |
| `PROJECT_MANAGER` | Managed projects and related tasks |
| `TEAM_MEMBER` | Assigned tasks and permitted operations |

Authorization is reflected in the frontend and enforced by the backend.

The backend remains the authoritative security layer.

### 4. Project Management

- Project creation
- Project updates
- Project archival
- Project restoration
- Project status management
- Project manager assignment
- Organization-level project isolation

### 5. Task Management

- Task creation and updates
- Task assignment
- Status management
- Priority management
- Project association
- Due dates
- Filtering
- Sorting
- Pagination

### 6. Dashboard and Analytics

Dashboard analytics include:

- Total tasks
- Completed tasks
- Pending tasks
- Overdue tasks
- Tasks grouped by status
- Tasks grouped by priority

Resource allocation analytics provide task distribution across team members.

### 7. Audit Logging

Important application operations are recorded through the audit logging system.

Tracked operations include:

- Organization creation
- User creation
- User activation
- User suspension
- Project creation
- Project updates
- Project archival
- Task creation
- Task updates
- Task assignment
- Task status changes

---

## Security Model

The application follows a layered security approach.

```text
            Incoming Request
                    |
                    v
             JWT Authentication
                    |
                    v
              Spring Security
                    |
                    v
               Tenant Resolution
                    |
                    v
              Role Authorization
                    |
                    v
          Service-Level Authorization
                    |
                    v
           Tenant-Scoped Data Access
                    |
                    v
                PostgreSQL
```

Frontend authorization controls the user interface and navigation. Backend authorization protects the actual resources and operations.

---

## Database Design

PostgreSQL is used as the primary relational database.

### Main Entities

```text
Organization
    |
    |-- Users
    |
    |-- Projects
    |      |
    |      |-- Tasks
    |             |
    |             |-- Assigned User
    |
    |-- Audit Logs
```

### Database Migrations

Flyway manages database schema changes through versioned migrations.

Current migrations:

- `V1__baseline.sql`
- `V2__add_project_organization_name_constraint.sql`

---

## Testing and Quality Assurance

### Backend Testing

Latest recorded backend test results:

| Metric | Result |
|---|---:|
| Tests run | 60 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |

**Result: BUILD SUCCESS**

The backend test suite covers:

- Analytics
- Application startup
- Project management
- Security
- Task management

### Frontend Verification

The following commands passed during the latest recorded verification:

```bash
npm run lint
npm run build
```

### CI/CD Pipeline

GitHub Actions is configured to automate backend verification.

The pipeline includes:

- PostgreSQL service for testing
- Maven test execution
- Application packaging
- Docker image build

The latest recorded CI pipeline execution completed successfully.

---

## Production Deployment

### Frontend – Vercel

The React application is deployed on Vercel.

Responsibilities:

- Hosting the production frontend
- Serving the React application
- SPA routing configuration
- Connecting to the backend REST API

### Backend – Render

The Spring Boot application is deployed on Render using Docker.

Responsibilities:

- Hosting the REST API
- JWT authentication
- Business logic
- Tenant-aware authorization
- Database communication

### Database – Neon

Neon PostgreSQL provides the production relational database.

The backend connects to Neon using environment-based database configuration.

### Production Verification

The following production workflows were successfully verified:

- Frontend application loads.
- User registration works.
- User login works.
- JWT authentication works for the verified login flow.
- Protected dashboard is accessible.
- Frontend-to-backend communication works.
- CORS configuration allows the deployed frontend.
- Backend connects to the production PostgreSQL database.
- Flyway migrations execute successfully during backend startup.

---

## Local Development

### Prerequisites

Install the following:

- Java 17+
- Maven or the included Maven Wrapper
- Node.js
- npm
- PostgreSQL 18+
- Git
- Docker and Docker Compose (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/srinivasareddykovvuri116-dot/enterprise-asset-management-platform.git

cd enterprise-asset-management-platform
```

### 2. Configure the Backend

Configure your local database connection and required environment variables.

Do not place production credentials in source-controlled configuration files.

### 3. Run the Backend

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL:

```text
http://localhost:8080
```

### 4. Run the Frontend

Open another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### 5. Run with Docker Compose

The repository includes Dockerfiles and a Docker Compose configuration for local containerized development.

Configure the required environment variables:

- `POSTGRES_PASSWORD`
- `JWT_SECRET`

Then execute:

```powershell
docker compose up --build
```

Do not commit populated `.env` files, passwords, JWT secrets, or database credentials.

---

## Environment Variables

Configure environment variables separately for local development and production.

### Backend

- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `POSTGRES_PASSWORD`
- `JWT_SECRET`
- `SPRING_PROFILES_ACTIVE`

### Frontend

- `VITE_API_BASE_URL`

The frontend environment variable specifies the backend API base URL.

**Important:** Vite exposes `VITE_` variables to the browser. Never store secrets in frontend environment variables.

Use the provided `frontend/.env.example` as a configuration reference.

Production credentials should be configured through the respective hosting platforms.

---

## Project Structure

```text
assetmanagement/
|
|-- .github/
|   |-- workflows/
|
|-- frontend/
|   |-- src/
|   |   |-- api/
|   |   |-- components/
|   |   |-- layouts/
|   |   |-- pages/
|   |   |-- routes/
|   |   |-- store/
|   |
|   |-- Dockerfile
|   |-- package.json
|   |-- .env.example
|
|-- src/
|   |-- main/
|   |   |-- java/
|   |   |   |-- com/enterprise/assetmanagement/
|   |   |       |-- analytics/
|   |   |       |-- audit/
|   |   |       |-- config/
|   |   |       |-- dashboard/
|   |   |       |-- exception/
|   |   |       |-- organization/
|   |   |       |-- project/
|   |   |       |-- security/
|   |   |       |-- task/
|   |   |       |-- tenant/
|   |   |       |-- user/
|   |   |
|   |   |-- resources/
|   |       |-- db/migration/
|   |       |-- application.properties
|   |
|   |-- test/
|       |-- java/
|       |-- resources/
|
|-- docs/
|   |-- architecture.png
|
|-- Dockerfile
|-- docker-compose.yml
|-- pom.xml
|-- mvnw
|-- mvnw.cmd
|-- .gitignore
|-- README.md
```

---

## Future Improvements

The current application focuses on multi-tenant workflows, authentication, authorization, project and task management, analytics, audit logging, automated testing, and cloud deployment.

Potential future improvements include:

- Distributed tracing
- Advanced metrics and observability
- Centralized log aggregation
- Additional performance optimization

These are not currently claimed as implemented features.

---

## License

This project is intended as a software engineering portfolio project.