# Xarvis Portal - Full Stack Authentication System

Developed by *Akash*

A secure and modern Full-Stack Authentication Web Application featuring Spring Boot on the backend, React on the frontend, and MySQL for database management. The application supports traditional email/password authentication along with OAuth2 social logins.

---

## 🚀 Features

* *Custom Brand Identity:* Personalized architecture under the *Xarvis Portal* ecosystem.
* *Dual Auth Support:* Seamless switching between standard form logins and OAuth2 providers (Google, Facebook, GitHub).
* *Automated Database Lifecycle:* Configured with intelligent dynamic database creation triggers (createDatabaseIfNotExist=true).
* *Decoupled Architecture:* Clean separation of concerns between the Spring Boot REST API and the React SPA frontend.

---

## 🛠️ Tech Stack

* *Frontend:* React.js, React Router, Bootstrap / Custom CSS
* *Backend:* Spring Boot, Spring Security, Spring Data JPA, Hibernate
* *Database:* MySQL (xarvis_db)
* *Security:* OAuth2, JWT (JSON Web Tokens)

---

## ⚙️ Project Structure & Configuration

### Backend Setup (application.yml)
The backend automatically provisions its database context upon booting up. The active configuration targets:
* *Database Name:* xarvis_db
* *Port:* 8080

### Frontend Setup (package.json)
The client application runs securely on an isolated pipeline:
* *Application Name:* xarvis-portal
* *Default Ports:* 3000 / 3001
