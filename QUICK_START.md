# Quick Start Guide - Queue Management System

## 🚀 Getting Started in 5 Minutes

### Prerequisites
- Node.js 18+ installed
- MySQL 8.0+ installed and running
- Git (optional)

---

## Step 1: Start MySQL Server

**Windows:**
```bash
mysql -u root -p
```

**Mac (via Homebrew):**
```bash
brew services start mysql
```

**Linux:**
```bash
sudo systemctl start mysql
```

---

## Step 2: Create Environment File

Copy `.env.local.example` to `.env.local`:

```bash
cp .env.local.example .env.local
```

Edit `.env.local` with your MySQL credentials:
```
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=meru_queue_system
```

---

## Step 3: Create Database

### Option A: Command Line (Fastest)
```bash
mysql -u root -p < scripts/create-queue-db.sql
```

### Option B: Copy-Paste SQL Script
1. Visit `http://localhost:3000/setup`
2. Click "Copy" on the SQL script
3. Open MySQL client
4. Paste and execute

### Option C: MySQL Workbench
1. Open MySQL Workbench
2. File → Open SQL Script
3. Select `scripts/create-queue-db.sql`
4. Click Execute button (⚡)

---

## Step 4: Start Application

```bash
npm install
npm run dev
```

Visit: **http://localhost:3000**

---

## Step 5: Login and Test

### Student Interface
- Go to: http://localhost:3000/student
- Select department and generate queue number

### Staff Dashboard
- Go to: http://localhost:3000/staff/login
- **Staff ID:** `STF001`
- **Password:** `demo123`
- **Department:** Finance
- **Window:** 1

### Admin Dashboard
- Go to: http://localhost:3000/admin/login
- **Username:** `admin`
- **Password:** `demo123`

### Queue Display Screen
- Go to: http://localhost:3000/display
- Shows real-time queues for all departments

---

## Database Tables Created

| Table | Purpose |
|-------|---------|
| `departments` | Finance, Admissions, ICT Support |
| `queue_entries` | All queue numbers with status tracking |
| `staff` | Staff member accounts (4 demo users) |
| `admin_users` | Admin accounts (1 demo user) |
| `sessions` | Login session management |
| `queue_logs` | Daily analytics summaries |

---

## Setup Status Page

Visit http://localhost:3000/setup to:
- ✅ Check database connection
- 📋 View all setup instructions
- 📄 Copy SQL script
- 🔑 See demo credentials

---

## Troubleshooting

### "MySQL is not running"
```bash
# Start MySQL
mysql.server start    # Mac
mysqld               # Windows
sudo service mysql start  # Linux
```

### "Connection refused"
- Check `.env.local` credentials
- Verify MySQL user exists
- Ensure MySQL port 3306 is open

### "Database doesn't exist"
- Run the SQL script again
- Check for errors in MySQL output

### "Module not found: mysql2"
```bash
npm install mysql2
```

---

## Demo Workflow

1. **As Student:**
   - Go to `/student`
   - Select "Finance"
   - Get queue number (e.g., FIN-123456)

2. **As Staff:**
   - Login at `/staff/login` (STF001 / demo123)
   - Click "Serve Next" on Finance queue
   - Customer number shows: FIN-123456
   - Click "Complete" when done

3. **As Admin:**
   - Login at `/admin/login` (admin / demo123)
   - View analytics dashboard
   - See stats: total served, avg wait time, throughput

4. **Public Display:**
   - Check `/display` screen
   - Shows current serving number and queue count

---

## System Features

✅ Real-time queue management
✅ Multi-window support (2-5 windows per department)
✅ Service time tracking
✅ Performance analytics
✅ Staff authentication
✅ Admin reporting
✅ Data persistence in MySQL
✅ Responsive design

---

## Next Steps

- Review `/SYSTEM_ARCHITECTURE.md` for system design
- Check `/TESTING_GUIDE.md` for detailed test cases
- Read `/DATABASE_SCHEMA.md` for database details
- Deploy to production with proper SSL/HTTPS

---

## Support

For issues or questions:
1. Check `/MYSQL_SETUP.md` for detailed setup guide
2. Review `/SYSTEM_ARCHITECTURE.md` for design patterns
3. Check application logs for errors

---

**System Ready!** You now have a fully functional Queue Management System for Meru University. 🎉
