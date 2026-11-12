# Forma — Interior Design Platform

**CSIT314 Software Development Methodologies | Team Error404**

Forma is a web application for managing interior design projects and connecting customers with interior design studios. The application was developed as a CSIT314 group project using a Java Spring Boot backend, a React frontend, and an H2 database.

## 1. Main Features

The codebase includes the following functional areas:

- **User Administration:** User profiles, accounts, and account status management.
- **Company Management:** Management of interior design company information.
- **Interior Design Project (IDP) Management:** Creation, viewing, updating, searching, and deletion of current and completed projects.
- **Customer Functions:** Discovering and viewing projects, searching available designs, and saving projects to a personal shortlist.
- **Interest Tracking:** Recording and viewing project-detail visits and active shortlist counts.
- **Platform Management:** Managing IDP categories and generating daily, weekly, and monthly activity reports, with CSV export available on the reporting page.
- **Authentication:** Login and logout flows for the application's user roles.

For user-story definitions, implementation evidence, test results, and design diagrams, consult the team's final report. The presence of a feature in this overview is not a claim that every user story has been independently verified.

## 2. Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite 5, JavaScript, CSS |
| Backend | Java 17, Spring Boot 3.3, Spring Web, Spring Data JPA |
| Database | H2 (file-backed database for local development and demonstration) |
| Build and tests | Maven, npm, JUnit / Spring Boot Test, Node test runner |
| Containers | Docker, Docker Compose, Nginx |
| CI/CD configuration | GitHub Actions |

The Java backend uses an object-oriented design with Boundary, Controller/Control, Entity, and Repository classes, following the course's BCE-oriented approach.

## 3. Quick Start with Docker

**Prerequisite:** Docker Desktop running on macOS or Windows. Internet access may be required the first time images and dependencies are downloaded.

From the project root directory, run:

```bash
docker compose up --build
```

Open the web application at **http://localhost:3000**. The backend runs on port **8080**; for example, **http://localhost:8080/api/categories**.

Stop the running application with `Ctrl+C`, or remove containers with:

```bash
docker compose down
```

The Docker setup stores the H2 database in a named volume. **Do not run `docker compose down -v` unless you intend to delete that stored database volume.**

## 4. Run Locally Without Docker

**Prerequisites:** JDK 17, Maven 3.9 or later, Node.js 20 or later, and npm.

Open a terminal in the repository root, then start the backend:

```bash
cd backend
mvn spring-boot:run
```

In a **second terminal**, also starting from the repository root, run:

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser. Vite forwards development requests under `/api` to the backend on **http://localhost:8080**.

The local H2 file database is configured under `backend/data/` when the backend is started from the `backend` directory. The application configuration includes demonstration seed data for coursework use.

## 5. Run Tests and Build the Frontend

Run backend tests from the project root:

```bash
cd backend
mvn test
```

Run frontend tests and produce a production build from the project root:

```bash
cd frontend
npm install
npm test
npm run build
```

These are the commands configured or supported by the repository. **Test success should be established by running them in the target environment; it is not asserted here.**

## 6. CI/CD

The repository includes GitHub Actions workflows:

- `.github/workflows/ci.yml` — verifies the Java backend and tests/builds the React frontend on pushes and pull requests targeting `main`.
- `.github/workflows/delivery.yml` — verifies the application and builds/publishes versioned container images to GitHub Container Registry when a `v*` tag is pushed.

Publishing images is not the same as deploying them to a production hosting environment. Refer to the final report for actual project CI/CD evidence.

## 7. Project Structure

```text
.github/workflows/       Continuous integration and container delivery workflows
backend/                 Spring Boot application, persistence and backend tests
  src/main/java/         Boundary, controller, entity and repository classes
  src/main/resources/    Application and environment configuration
  src/test/java/         Backend test sources
frontend/                React application, Vite configuration and frontend tests
docs/                    Architecture, API contracts, team and project documents
scripts/                 Environment and helper scripts
compose.yaml             Docker Compose configuration
README.md                Project setup and overview
```

## 8. Development and Deployment Notes

- H2 and Hibernate `ddl-auto: update` are used for coursework development and demonstration. A production system would require appropriate database migrations, backups, security review, and deployment configuration.
- Do not commit generated folders such as `backend/target/` or `frontend/node_modules/`.
- Application ports **3000**, **5173**, and **8080** must be available unless their configurations are changed.
- For detailed design, user stories, test evidence, Scrum records, and discussion of ethical/data-driven development, refer to the final project report and the documents in `docs/`.
