# Enterprise Human Resource Management System (HRMS)

A complete, enterprise-grade, full-stack Human Resource Management System built with a Node.js + Express.js Controller-Service-Repository backend and a React + Redux Toolkit + Tailwind CSS frontend.

---

## Folder Structure Guide

```
enterprise-hrms/
├── backend/
│   ├── config/             # Database, Logger, and Config settings
│   ├── controllers/        # Request handling and routing logic
│   ├── middleware/         # Auth, Error handlers, and RBAC gatekeepers
│   ├── prisma/             # Prisma ORM Schema definition
│   ├── repositories/       # Direct DB queries and Transaction controls
│   ├── routes/             # REST Endpoints configuration
│   ├── services/           # Business Logic layer
│   ├── utils/              # Mailer, Uploader, Cron jobs
│   ├── validators/         # Joi body validator schemas
│   ├── uploads/            # Multer file storage
│   ├── __tests__/          # Integration and advanced Auth tests
│   ├── package.json
│   └── index.js
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable layout and inputs (ProtectedRoute)
│   │   ├── context/        # ThemeContext
│   │   ├── pages/          # Auth, Profile, Leaves, Assets, Admin pages
│   │   ├── redux/          # Store and Auth Slices (Redux Toolkit)
│   │   ├── services/       # Axios client with Token Refresh Interceptor
│   │   ├── index.css       # Tailwind + glassmorphic styles
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   ├── tailwind.config.js
│   └── postcss.config.js
├── docker-compose.yml
└── README.md
```

---

## Database ER Diagram

Below is the database entity-relationship schema representation:

```mermaid
erDiagram
    DEPARTMENTS ||--o{ USERS : "contains"
    USERS ||--|| EMPLOYEE_PROFILES : "has_profile"
    USERS ||--o{ EMPLOYEE_SKILLS : "possesses"
    SKILLS ||--o{ EMPLOYEE_SKILLS : "assigned_to"
    USERS ||--o{ LEAVE_BALANCE : "has_balance"
    LEAVE_TYPES ||--o{ LEAVE_BALANCE : "category_for"
    USERS ||--o{ LEAVE_APPLICATIONS : "applies"
    LEAVE_TYPES ||--o{ LEAVE_APPLICATIONS : "type_of"
    LEAVE_APPLICATIONS ||--o{ APPROVAL_HISTORY : "evaluated_by"
    USERS ||--o{ APPROVAL_HISTORY : "processed_by"
    ASSETS ||--o{ ASSET_ALLOCATIONS : "allocations_of"
    USERS ||--o{ ASSET_ALLOCATIONS : "assigned_to"
    USERS ||--o{ ASSET_ALLOCATIONS : "allocated_by"
    ASSETS ||--o{ ASSET_HISTORY : "history_of"
    USERS ||--o{ AUDIT_LOGS : "triggered_by"
    USERS ||--o{ NOTIFICATIONS : "receives"

    USERS {
        uuid id PK
        string email
        string password_hash
        user_role role
        boolean is_active
        boolean is_verified
        string verification_token
        string reset_password_token
        timestamp reset_password_expires
        uuid department_id FK
        timestamp created_at
    }

    EMPLOYEE_PROFILES {
        uuid id PK
        uuid user_id FK
        string first_name
        string last_name
        string phone
        decimal salary
        string avatar_url
        string[] document_urls
        date hire_date
    }

    LEAVE_BALANCE {
        uuid id PK
        uuid user_id FK
        uuid leave_type_id FK
        int allocated_days
        int used_days
        int pending_days
    }
    
    ASSETS {
        uuid id PK
        string name
        string serial_number
        string type
        asset_status status
    }
```

---

## API Documentation

### 1. Authentication & Authorization
- `POST /api/auth/register` - Create user profile and send email verification.
- `POST /api/auth/login` - Authenticate, set refresh cookie, and return token.
- `POST /api/auth/verify-email` - Verify email using token.
- `POST /api/auth/forgot-password` - Request a password reset link.
- `POST /api/auth/reset-password` - Reset password using link token.
- `POST /api/auth/refresh` - Rotate access tokens.
- `POST /api/auth/logout` - Clear refresh cookies and exit.
- `GET /api/auth/me` - Retrieve current session details (Protected).

### 2. Employee Profile Management
- `GET /api/employees/directory` - Paginated & searchable employee list (Protected).
- `GET /api/employees/departments` - List corporate departments (Protected).
- `POST /api/employees/departments` - Register a new department (Admin).
- `GET /api/employees/:id` - Fetch individual profile details (Protected).
- `PUT /api/employees/:id` - Update employee profile, skills, and documents (Owner/Admin).
- `PATCH /api/employees/:id/status` - Toggle active status of user account (Admin).

### 3. Leave Management (Transactions)
- `GET /api/leaves/balances` - Check current leave balances (Protected).
- `GET /api/leaves/types` - List available leave categories (Protected).
- `GET /api/leaves/applications` - Searchable approval history and pipeline (Protected).
- `POST /api/leaves/apply` - Transactionally request leave and block pending days (Protected).
- `PATCH /api/leaves/applications/:id/process` - Approve/Reject leave with balance update (Admin/HR/Manager).

### 4. Asset Management
- `GET /api/assets` - Searchable asset list (Protected).
- `POST /api/assets` - Add asset to inventory (Admin/HR).
- `POST /api/assets/:id/allocate` - Allocate available device to employee (Admin/HR).
- `POST /api/assets/:id/return` - Process return/retirement of device (Admin/HR).
- `GET /api/assets/:id` - Fetch asset details and allocation logs timeline (Protected).

---

## Project Setup Guide

### Local Development Setup

#### Prerequisites:
- Node.js (v20+)
- PostgreSQL (running locally or in Docker)

#### Steps:
1. **Database initialization**:
   Create a database named `enterprise_hrms` in your local PostgreSQL client.
2. **Backend Config**:
   Configure `backend/.env.development` with correct database credentials:
   ```env
   PORT=5001
   DB_USER=postgres
   DB_PASSWORD=your_postgres_password
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=enterprise_hrms
   DATABASE_URL="postgresql://postgres:your_postgres_password@localhost:5432/enterprise_hrms?schema=public"
   ```
3. **Seed Database**:
   ```bash
   cd backend
   npm install
   # Initializes schema.sql and seeds default records:
   node config/seed.js
   ```
4. **Run Backend Service**:
   ```bash
   npm run dev
   ```
5. **Run Frontend**:
   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your web browser.

---

### Docker Compose Setup

Run the entire stack (PostgreSQL + Express Backend + React Nginx Frontend) in one command:
```bash
docker-compose up --build
```
- Frontend: [http://localhost](http://localhost)
- Backend: [http://localhost:5000](http://localhost:5000)

---

## Deployment Guide

### Vercel (Frontend)
1. Add a `vercel.json` rewrite file to proxy `/api` requests:
   ```json
   {
     "rewrites": [
       { "source": "/api/(.*)", "destination": "https://your-backend-render-url.onrender.com/api/$1" }
     ]
   }
   ```
2. Import the `frontend` folder to Vercel, set build command as `npm run build` and output directory as `dist`.

### Render (Backend)
1. Create a **Web Service** on Render and connect the backend repository directory.
2. Add environment variables matching `backend/.env.production` (such as `DATABASE_URL`, `JWT_ACCESS_SECRET`, etc.).
3. Set the start command to `node index.js`.

### Render / AWS / Supabase (PostgreSQL)
1. Create a hosted PostgreSQL database on **Supabase** or **Render Databases**.
2. Retrieve the connection string and use it as `DATABASE_URL` for your production environment variables.
