# Task & Workflow Management API

A secure backend API for a medium-complexity task and workflow management system built with Node.js, Express, Sequelize ORM, and PostgreSQL.

## Setup Instructions

### Prerequisites

- Node.js (v18+ LTS)
- PostgreSQL installed and running
- npm or yarn

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Assessment_Node
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3001
DB_NAME=taskdb
DB_USER=postgres
DB_PASS=postgres
DB_HOST=localhost
DB_PORT=5433
JWT_SECRET=mysecretkey12
NODE_ENV=development
```

### 4. Database Setup

Make sure PostgreSQL is running and create the database:

```bash
# Connect to PostgreSQL and create the database
psql -U postgres -p 5433
CREATE DATABASE taskdb;
\q
```

### 5. Run Migrations

```bash
npx sequelize-cli db:migrate
```

### 6. Seed the Database

This creates two test users:
- **Admin**: admin@example.com / admin123
- **User**: user@example.com / user123

```bash
npx sequelize-cli db:seed:all
```

### 7. Start the Server

```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

The server will start on `http://localhost:3001`

## API Usage

### Authentication

#### Login
```
POST /auth/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "admin123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOi...",
    "user": {
      "id": "uuid",
      "name": "Admin User",
      "email": "admin@example.com",
      "role": "ADMIN"
    }
  }
}
```


for api call also atteched in mail api postman callections