# Digital Queue Management System - Setup Checklist

## Pre-Installation Requirements

- [ ] MySQL Server installed and running (localhost:3306)
- [ ] Node.js v18+ installed
- [ ] npm or yarn package manager
- [ ] Basic command line knowledge
- [ ] Text editor or IDE

---

## Installation Steps

### Step 1: Clone/Extract Project
```bash
# If using git
git clone <repository-url>
cd queue-management-system

# Or extract the downloaded ZIP file
```
**Status:** ☐ Complete

---

### Step 2: Verify MySQL is Running

**Windows:**
```bash
# Check if MySQL is running
mysql -u root -p -e "SHOW DATABASES;"

# If not running, start it
net start MySQL80
```

**Mac:**
```bash
mysql.server status
mysql.server start
```

**Linux:**
```bash
sudo systemctl status mysql
sudo systemctl start mysql
```

**Status:** ☐ MySQL running ☐ Can connect with `mysql -u root`

---

### Step 3: Create Database Schema

```bash
# Navigate to project root
cd /path/to/queue-management-system

# Run the database setup script
mysql -u root < scripts/create-queue-db.sql

# If you have a MySQL password
mysql -u root -p < scripts/create-queue-db.sql
```

**Verify database created:**
```bash
mysql -u root -e "USE meru_queue_system; SHOW TABLES;"
```

Should show 6 tables: departments, queue_entries, staff, admin_users, sessions, queue_logs

**Status:** ☐ Database created ☐ All tables visible

---

### Step 4: Configure Environment Variables

```bash
# Copy the example file
cp .env.local.example .env.local

# Edit .env.local with your MySQL credentials
# Use your preferred editor:
nano .env.local      # Linux/Mac
code .env.local      # VS Code
notepad .env.local   # Windows
```

**Edit these fields:**
```env
DB_HOST=localhost           # Usually stays as-is
DB_USER=root                # Your MySQL user
DB_PASSWORD=                # Your MySQL password (leave empty if none)
DB_NAME=meru_queue_system   # Keep as-is
```

**Save the file**

**Status:** ☐ .env.local created ☐ Credentials entered

---

### Step 5: Install Node Dependencies

```bash
# Navigate to project root if not already there
cd /path/to/queue-management-system

# Install all dependencies
npm install

# Wait for installation to complete (2-5 minutes)
```

**Verify installation:**
```bash
npm list | grep mysql2
npm list | grep bcryptjs
```

Should show both packages installed

**Status:** ☐ npm install complete ☐ Dependencies verified

---

### Step 6: Test Database Connection

```bash
# Try to start the application
npm run dev

# Watch for any error messages in the console
# You should see "Server running at http://localhost:3000"
```

**If you see database connection errors:**
1. Check MySQL is running
2. Verify credentials in .env.local
3. Check database name is `meru_queue_system`

**If successful:** Ctrl+C to stop the server

**Status:** ☐ Database connection successful

---

## Pre-Launch Verification

### ✅ Verify All Components

**Database Tables:**
```bash
mysql -u root meru_queue_system -e "SELECT COUNT(*) as staff_count FROM staff;"
```
Should show: 4 staff members

```bash
mysql -u root meru_queue_system -e "SELECT NAME FROM departments;"
```
Should show: Finance, Admissions, ICT Support

**Status:** ☐ Staff accounts created ☐ Departments created

---

## Launch Application

### Step 1: Start Development Server

```bash
npm run dev
```

**Expected output:**
```
> next dev
  ▲ Next.js 16.0.0
  - Local:        http://localhost:3000
  - Environments: .env.local

 ✓ Ready in 2.1s
```

**Status:** ☐ Server started ☐ No errors in console

---

### Step 2: Access Application

Open your web browser and navigate to:
```
http://localhost:3000
```

You should see the **Meru University Queue Management System** homepage

**Status:** ☐ Homepage loads ☐ All sections visible

---

## Quick Test (5 minutes)

Follow these steps to verify everything works:

### Test 1: Generate Queue Number
1. Go to **Student Interface** (/student)
2. Select **Finance** department
3. Click **Get Queue Number**
4. **Verify:** You see a queue number like `FINANCE-XXXXXX`

**Status:** ☐ Queue number generated

---

### Test 2: Staff Login
1. Go to **Staff Login** (/staff/login)
2. Enter:
   - Staff ID: `STF001`
   - Password: `demo123`
   - Department: `Finance`
   - Window: `1`
3. Click **Login**
4. **Verify:** You see the Staff Dashboard with your queue entry

**Status:** ☐ Staff logged in ☐ Queue visible

---

### Test 3: Serve Customer
1. On Staff Dashboard, find your queue entry
2. Click **Serve** button
3. **Verify:** Status changes to "Serving"

**Status:** ☐ Service started

---

### Test 4: Complete Service
1. Click **Mark Complete** button
2. **Verify:** Status changes to "Completed"

**Status:** ☐ Service completed

---

### Test 5: View Analytics
1. Go to **Admin Login** (/admin/login)
2. Enter:
   - Username: `admin`
   - Password: `demo123`
3. Click **Login**
4. **Verify:** Analytics show 1 customer served

**Status:** ☐ Analytics working

---

## Post-Launch Checklist

### Application Health
- [ ] Homepage loads correctly
- [ ] All navigation links work
- [ ] No console errors (F12 to check)
- [ ] Responsive design works on mobile

### Student Interface
- [ ] Can generate queue numbers
- [ ] Queue numbers unique per department
- [ ] Timestamp displays correctly

### Staff Dashboard
- [ ] Can log in with demo credentials
- [ ] Queue list shows waiting customers
- [ ] Can mark customers as serving
- [ ] Can mark customers as completed
- [ ] Service timer works correctly

### Display Screen
- [ ] Display updates in real-time
- [ ] Shows current serving numbers
- [ ] Shows waiting count per department

### Admin Dashboard
- [ ] Can log in with admin credentials
- [ ] Metrics calculate correctly
- [ ] Department breakdown shows accurate data

### Database
- [ ] Data persists after page refresh
- [ ] Data persists after server restart
- [ ] No SQL errors in console

---

## Troubleshooting Quick Reference

| Problem | Solution |
|---------|----------|
| **"Cannot connect to database"** | Check MySQL running: `mysql -u root -p` |
| **"Database not found"** | Run: `mysql -u root < scripts/create-queue-db.sql` |
| **"ERR_MODULE_NOT_FOUND"** | Run: `npm install` |
| **Port 3000 already in use** | Kill process or use `npm run dev -- -p 3001` |
| **Staff ID not found** | Verify demo data: `mysql -u root meru_queue_system -e "SELECT * FROM staff;"` |
| **No queue entries appearing** | Check browser console for API errors (F12) |

---

## Success Indicators

✅ **System is ready when:**

1. Application starts without errors
2. All pages load correctly
3. Can generate queue numbers
4. Can log in as staff
5. Can serve and complete customers
6. Display screen shows current numbers
7. Analytics show accurate metrics
8. Data persists after page refresh
9. Database queries execute in < 200ms

---

## Common Issues & Solutions

### Issue: "Cannot find database meru_queue_system"
**Solution:**
```bash
# Check if database exists
mysql -u root -e "SHOW DATABASES;" | grep meru

# If not exists, recreate
mysql -u root < scripts/create-queue-db.sql
```

---

### Issue: "Unexpected token U in JSON at position 0"
**Solution:**
- Check API response format in Network tab (F12)
- Verify database is running
- Clear browser cache (Ctrl+Shift+Delete)

---

### Issue: "Staff connection timeout"
**Solution:**
```bash
# Increase connection timeout in lib/db.ts
// Change connectionLimit from 10 to 20
```

---

### Issue: "Port 3000 already in use"
**Solution:**
```bash
# Use different port
npm run dev -- -p 3001

# Or kill process using port 3000
# Windows: netstat -ano | findstr :3000
# Mac/Linux: lsof -i :3000
```

---

## Security Notes (Before Production)

⚠️ **IMPORTANT:** These steps are required before deploying to production:

- [ ] Change demo staff passwords in database
- [ ] Change demo admin password
- [ ] Use strong, unique credentials
- [ ] Enable SSL/HTTPS
- [ ] Configure firewall rules
- [ ] Set up automated backups
- [ ] Enable database authentication
- [ ] Implement rate limiting
- [ ] Add audit logging
- [ ] Regular security updates

---

## Next Steps

### Immediate (Today)
- [ ] Complete setup checklist
- [ ] Run quick test (5 tests above)
- [ ] Verify all features working

### Short-term (This Week)
- [ ] Read SYSTEM_ARCHITECTURE.md
- [ ] Review DATABASE_SCHEMA.md
- [ ] Plan hardware for displays (LCD screens)
- [ ] Plan staff training

### Medium-term (This Month)
- [ ] Configure hardware (push buttons, LCD displays)
- [ ] Plan deployment to production server
- [ ] Design staff training program
- [ ] Set up backup procedures

---

## Getting Help

### Documentation
- **Setup Questions:** See MYSQL_SETUP.md
- **Database Questions:** See DATABASE_SCHEMA.md
- **Architecture Questions:** See SYSTEM_ARCHITECTURE.md
- **Testing Questions:** See TESTING_GUIDE.md
- **Implementation Details:** See IMPLEMENTATION_SUMMARY.md

### Common Tasks

**Database backup:**
```bash
mysqldump -u root -p meru_queue_system > backup.sql
```

**Restore from backup:**
```bash
mysql -u root -p meru_queue_system < backup.sql
```

**View today's queue data:**
```bash
mysql -u root -p -e "SELECT * FROM meru_queue_system.queue_entries WHERE DATE(generated_at) = CURDATE();"
```

---

## Final Checklist

Before considering setup complete:

- [ ] MySQL database created
- [ ] Environment variables configured
- [ ] Dependencies installed
- [ ] Application starts without errors
- [ ] Homepage accessible at http://localhost:3000
- [ ] All 5 quick tests pass
- [ ] No console errors or warnings
- [ ] Database data persists
- [ ] Ready to begin staffing and training

---

## Status Summary

| Component | Status |
|-----------|--------|
| MySQL Database | ☐ Installed |
| Schema | ☐ Created |
| Environment | ☐ Configured |
| Dependencies | ☐ Installed |
| Application | ☐ Running |
| Tests | ☐ Passed |
| Ready for Use | ☐ YES |

---

**Setup Date:** _______________

**Prepared By:** _______________

**Notes:** _______________________________________________

---

**Congratulations! Your Digital Queue Management System is now set up and ready to use!**

For support or questions, refer to the documentation files included in the project.
