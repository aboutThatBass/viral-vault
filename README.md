# Viral Vault

An e-commerce platform for trending social media products, developed by the Code Goats for CS 3773 – Software Engineering.

## Getting Started

### Prerequisites

- Java JDK 17 or newer
- Node.js 22.12+ (a supported LTS release recommended)
- npm

Maven and SQLite do not require separate installations.

### 1. Start the Backend

From the root of the repository:

**Windows (PowerShell):**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw spring-boot:run
```

The backend runs at http://localhost:8080. Missing SQLite database tables are initialized on startup.

### 2. Start the Frontend

Open a second terminal from the root of the repository:

```bash
cd frontend
npm install
npm run dev
```

If Windows PowerShell blocks npm scripts due to its execution policy, use:

```powershell
npm.cmd install
npm.cmd run dev
```

### 3. Open the Application

Navigate to **http://localhost:5173** in your browser.

Keep both terminals running while using the application. Press `Ctrl+C` in each terminal to stop the servers.

---

## About

Viral Vault is a full-stack online storefront designed to make discovering and purchasing trending products simple. The application includes a customer-facing storefront and an administrative dashboard for managing store operations.

**Live deployment:** https://viralvault.ryanjhuston.com/

## Features

### Customer Storefront

- Product catalog and individual product pages
- Account registration and authentication
- Customer profile management
- Shopping cart
- Checkout
- Discount codes
- Order history

### Administrative Dashboard

- Administrator authentication
- Product and inventory management
- Customer account management
- Order management
- Discount code management
- Product sales and promotions

## Technology Stack

| Technology | Purpose |
|---|---|
| Svelte 5 | Reactive user interface |
| SvelteKit | Frontend application framework |
| TypeScript | Frontend development |
| Vite | Development server and build tooling |
| Java 17 | Backend development |
| Spring Boot | Backend application framework |
| Spring MVC | REST API endpoints |
| Spring JDBC | Database access |
| SQLite | Persistent data storage |
| BCrypt | Password hashing |
| Maven | Backend dependency management and builds |
| Lucide | Interface icons |

## Architecture

Viral Vault uses a client-server architecture with separate frontend and backend applications.

```text
SvelteKit Frontend
        |
     REST API
        |
Spring Boot Backend
        |
    Spring JDBC
        |
  SQLite Database
```

The frontend handles user interaction and communicates with the backend through REST API endpoints. The backend handles application logic, authentication, and database operations.

## Project Structure

```text
viral-vault/
├── frontend/
│   ├── src/
│   │   ├── lib/
│   │   └── routes/
│   ├── package.json
│   └── vite.config.ts
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── BACKLOG.md
└── README.md
```

## Development

### Frontend Type Checking

From the `frontend` directory:

```bash
npm run check
```

### Frontend Production Build

```bash
npm run build
```

### Backend Build and Verification

From the root of the repository:

**Windows:**

```powershell
.\mvnw.cmd verify
```

**macOS / Linux:**

```bash
./mvnw verify
```

## Contributors

Developed by the **Code Goats** as a collaborative semester project for CS 3773 – Software Engineering at the University of Texas at San Antonio.

- [aboutThatBass](https://github.com/aboutThatBass)
- [elGoge29](https://github.com/elGoge29)
- [JackStothoff](https://github.com/JackStothoff)
- [Joshabe1234](https://github.com/Joshabe1234)
- [Marsbars07](https://github.com/Marsbars07)
- [Pcordova01](https://github.com/Pcordova01)
