# Smart Ration Queue

A full-stack appointment and queue management system for the Public Distribution System (PDS) and Fair Price Shops. The application is designed to help beneficiaries book collection slots and help shop staff manage capacity.

## Architecture

The solution is split into two applications:

- **Frontend:** React 19, Vite, and Tailwind CSS
- **Backend:** Spring Boot 3, Java 17, Maven, and MySQL

## Core Capabilities

- Role-based experiences for beneficiaries, dealers, and administrators
- Beneficiary registration and authentication
- Ration collection slot management
- Appointment booking and booking history
- Dealer and shop administration

## Run Locally

### Frontend

Prerequisites: Node.js and npm.

```bash
git clone https://github.com/DaraNithin25/smart-ration-queue-frontend.git
cd smart-ration-queue-frontend
npm install
```

Create a local `.env` file and configure the backend URL:

```env
VITE_API_BASE_URL=http://localhost:8080
```

Start the development server:

```bash
npm run dev
```

### Backend

Clone the backend repository and configure the MySQL connection using local environment variables or an untracked local configuration file. Never commit database passwords, tokens, or demo credentials.

Run the Spring Boot application with Maven:

```bash
mvn spring-boot:run
```

## API Overview

The backend exposes endpoints for authentication, queue slots, bookings, and administration under the `/api` namespace.

## Security

- Keep secrets out of source control.
- Use local configuration for database credentials.
- Replace development credentials before deploying.
