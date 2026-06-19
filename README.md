QuizzApp
A full-stack quiz web application built with Spring Boot and React + TypeScript, featuring OAuth2 social login, JWT authentication, and production deployment on AWS via Docker.


Tech Stack
Layer
Technology
Backend
Java 21, Spring Boot 3.2, Spring Security, Spring Data JPA
Frontend
React 18, TypeScript, Vite, React Router v6
Database
PostgreSQL 15, Flyway (migrations)
Auth
OAuth2 (Google & GitHub), JWT (access + refresh tokens)
API Docs
OpenAPI / Swagger UI
DevOps
Docker, Nginx, AWS EC2, Let's Encrypt (SSL)



Features
Authentication

Social login via Google and GitHub (OAuth2)
Stateless JWT-based sessions with refresh token support
Role-based access control (USER / ADMIN)

Quiz Functionality

Browse and play quizzes with multiple-choice questions
Track play history per user
Tag-based quiz categorization

Admin Panel

Manage users and assign roles
Create, update, and delete quizzes
Bulk import / export quizzes as JSON

Infrastructure

Dockerized backend and frontend
Nginx reverse proxy with HTTPS via Let's Encrypt
CI/CD via GitHub Actions (release workflow)


Project Structure
quizzapp/

├── backend/          # Spring Boot REST API

│   ├── controller/   # REST endpoints (Quiz, User, Token)

│   ├── model/        # JPA entities, request/response DTOs

│   ├── repository/   # Spring Data JPA repositories

│   ├── security/     # JWT filter, OAuth2 success handler

│   └── validator/    # Input validation logic

├── frontend/         # React + TypeScript SPA

│   ├── pages/

│   │   ├── Public/   # Home, Login, 404

│   │   ├── LoggedIn/ # Play Quiz, History

│   │   └── Admin/    # Manage Quizzes, Manage Users, Import/Export

│   ├── components/   # Reusable UI components

│   └── services/     # Axios API clients

├── database/         # Docker Compose for local PostgreSQL

└── aws/              # Docker Compose + Nginx configs for production


Architecture
Browser

│

▼

Nginx (reverse proxy, SSL termination)

├── /        → React SPA (frontend container)

└── /api     → Spring Boot REST API (backend container)

                      │

                      ▼

               PostgreSQL (AWS RDS or self-hosted)

The backend exposes a REST API consumed by the React frontend. Authentication is handled server-side: OAuth2 login redirects are processed by Spring Security, which issues JWT tokens returned to the frontend. Role-based guards protect both API routes and frontend pages.


Running Locally
Prerequisites
Java 21, Maven
Node.js 18+
Docker
1. Start the database
   cd database/

docker compose up
2. Configure the backend
   Edit backend/src/main/resources/application-local.yml and fill in:

GOOGLE_CLIENT_ID: <your-google-client-id>

GOOGLE_CLIENT_SECRET: <your-google-client-secret>

GITHUB_CLIENT_ID: <your-github-client-id>

GITHUB_CLIENT_SECRET: <your-github-client-secret>

JWT_SECRET: <your-jwt-secret>

ADMIN_EMAIL: <your-email>
3. Start the backend
   cd backend/

mvn spring-boot:run -Dspring-boot.run.profiles=local

Swagger UI available at: http://localhost:8080/swagger-ui.html
4. Start the frontend
   cd frontend/

npm ci

npm start

App available at: http://localhost:3000


Deployment (AWS EC2)
The app ships as two Docker images behind an Nginx reverse proxy, with SSL managed by Certbot.

# Copy config files to EC2

scp -i <ec2-ssh-key> aws/docker-compose.yml ubuntu@<ec2-host>:docker-compose.yml

scp -i <ec2-ssh-key> aws/nginx.http.conf ubuntu@<ec2-host>:nginx/conf/nginx.http.conf

# On the EC2 instance

docker compose up -d

docker compose run certbot certonly --webroot --webroot-path /var/www/certbot/ -d <your-domain>

# Copy HTTPS config and restart

scp -i <ec2-ssh-key> aws/nginx.https.conf ubuntu@<ec2-host>:nginx/conf/nginx.https.conf

docker compose restart


API Endpoints
Method
Path
Description
Auth
GET
/api/quizzes
List all quizzes
Public
GET
/api/quizzes/{id}
Get quiz by ID
Public
POST
/api/quizzes
Create quiz
Admin
PUT
/api/quizzes/{id}
Update quiz
Admin
DELETE
/api/quizzes/{id}
Delete quiz
Admin
GET
/api/quizzes/export
Export quizzes as JSON
Admin
POST
/api/quizzes/import
Import quizzes from JSON file
Admin
GET
/api/users
List all users
Admin
POST
/api/auth/refresh
Refresh JWT token
Authenticated



What I Learned
Building a production-grade REST API with Spring Boot and securing it with Spring Security + OAuth2
Implementing stateless JWT authentication with refresh token rotation
Structuring a React + TypeScript SPA with role-based routing
Containerizing a multi-service application with Docker and Nginx
Deploying to AWS EC2 with automated HTTPS via Let's Encrypt / Certbot



Built as part of a Udemy full-stack Java + React course.

