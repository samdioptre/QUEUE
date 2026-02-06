# Meru University Queue Management System - MySQL Setup Guide

## Database Setup Instructions

### 1. Prerequisites
- MySQL Server installed and running on your local machine
- MySQL running on `localhost:3307` (default port)

### 2. Create Database Schema

Run the SQL script to create the database and tables:

```bash
mysql -u root -p < scripts/create-queue-db.sql
```

If you don't have a MySQL password, use:
```bash
mysql -u root < scripts/create-queue-db.sql
```

This will:
- Create the `meru_queue_system` database
- Create all required tables (departments, queue_entries, staff, admin_users, sessions, queue_logs)
- Insert default departments (Finance, Admissions, ICT Support)
- Insert demo staff members and admin users

### 3. Configure Environment Variables

Create a `.env.local` file in the project root:

```bash
cp .env.local.example .env.local
```

Edit `.env.local` with your MySQL credentials:

```env
DB_HOST=127.0.0.1
DB_PORT=3307
DB_USER=root
DB_PASSWORD=Sam2024
DB_NAME=meru_queue_system
```

If your MySQL root user has no password, leave `DB_PASSWORD` empty.

### 4. Install Dependencies

```bash
npm install mysql2/promise bcryptjs
```

### 5. Run the Application

```bash
npm run dev
```

Access the system at `http://localhost:3000`

---

## System Credentials (Default Demo)

### Staff Login
- **Staff ID:** STF001
- **Password:** demo123
- **Name:** John Kipchoge
- **Department:** Finance

Additional staff accounts: STF002, STF003, STF004 (all with password: demo123)

### Admin Login
- **Username:** admin
- **Password:** demo123
- **Name:** System Administrator

---

## Database Schema Overview

### Departments Table
Stores information about each service department (Finance, Admissions, ICT Support)

### Queue Entries Table
Core table tracking all queue numbers:
- `queue_number` - Unique queue identifier (e.g., FINANCE-123456)
- `status` - waiting, serving, completed, cancelled
- `generated_at` - When the queue number was generated
- `service_started_at` - When service began
- `completed_at` - When service completed
- `service_duration_seconds` - Total service time

### Staff Table
Staff member credentials and assignment:
- `staff_id` - Login ID
- `password_hash` - Hashed password
- `full_name` - Staff member name
- `department_id` - Assigned department
- `window_number` - Service counter/window

### Admin Users Table
System administrators:
- `username` - Login username
- `password_hash` - Hashed password
- `full_name` - Admin name

### Sessions Table
Active login sessions (for production use)

### Queue Logs Table
Daily analytics and performance metrics

---

## API Endpoints

### Queue Operations
- `POST /api/queue/generate` - Generate new queue number
- `GET /api/queue/list` - Get queue for a department
- `POST /api/queue/serve` - Start serving a customer
- `POST /api/queue/complete` - Complete service

### Authentication
- `POST /api/staff/login` - Staff login
- `POST /api/admin/login` - Admin login

### Display & Analytics
- `GET /api/display` - Get current display data (for LCD screens)
- `GET /api/analytics` - Get performance analytics

---

## Troubleshooting

### MySQL Connection Error
```
Error: connect ECONNREFUSED 127.0.0.1:3306
```
**Solution:** Ensure MySQL is running. Start MySQL service:
- **Windows:** `net start MySQL80` (or your version)
- **Mac:** `mysql.server start`
- **Linux:** `sudo systemctl start mysql`

### Database Not Found
```
Error: ER_BAD_DB_ERROR: Unknown database 'meru_queue_system'
```
**Solution:** Run the SQL setup script:
```bash
mysql -u root -p < scripts/create-queue-db.sql
```

### Connection Timeout
Increase the MySQL connection pool size in `/lib/db.ts` if handling many simultaneous connections.

---

## Features

✅ Digital Queue Number Generation
✅ Multi-window Service Management
✅ Real-time Queue Display
✅ Service Time Tracking
✅ Performance Analytics
✅ Staff Authentication
✅ Admin Dashboard
✅ Persistent Database Storage
