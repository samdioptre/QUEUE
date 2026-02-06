# Queue Management System - Testing Guide

## Quick Start Testing

### 1. Database Verification

First, verify your MySQL database is set up correctly:

```bash
# Connect to MySQL and check the database
mysql -u root -p meru_queue_system

# Run these queries to verify:
SHOW TABLES;
SELECT * FROM departments;
SELECT * FROM staff LIMIT 1;
SELECT * FROM admin_users LIMIT 1;
```

Expected output:
- 6 tables created
- 3 departments (Finance, Admissions, ICT Support)
- At least 4 staff members
- 1 admin user

### 2. Start the Application

```bash
npm install
npm run dev
```

Access: `http://localhost:3000`

---

## End-to-End Testing Workflow

### Step 1: Student Queue Generation
1. Go to **Student Interface** (`/student`)
2. Select department: **Finance**
3. Click **Get Queue Number**
4. Write down the queue number (e.g., `FINANCE-123456`)
5. Verify the timestamp matches current time

**Expected Result:** Queue number displayed with timestamp

---

### Step 2: Staff Dashboard
1. Go to **Staff Login** (`/staff/login`)
2. Enter credentials:
   - Staff ID: `STF001`
   - Password: `demo123`
   - Department: `Finance`
   - Window: `1`
3. Click **Login**
4. You should see the **Staff Dashboard**

**Expected Result:** Staff dashboard shows queue list with your generated queue number

---

### Step 3: Serve Customer
1. On the Staff Dashboard, find the queue entry you generated
2. Click **Serve** button
3. Observe:
   - Status changes from "waiting" → "serving"
   - Service timer starts
   - Queue number shows as currently being served

**Expected Result:** Customer marked as being served, timer running

---

### Step 4: Complete Service
1. Wait a few seconds (to accumulate service time)
2. Click **Mark Complete**
3. Observe:
   - Status changes to "completed"
   - Service duration shows (e.g., "5 seconds")
   - Customer disappears from active queue

**Expected Result:** Service completed with duration recorded

---

### Step 5: Public Display Screen
1. Open a new tab/window
2. Go to **Display Screen** (`/display`)
3. View currently serving numbers for all departments
4. Create another queue entry for a different department
5. Verify it appears on the display

**Expected Result:** Display shows real-time queue status

---

### Step 6: Analytics Dashboard
1. Go to **Admin Login** (`/admin/login`)
2. Enter credentials:
   - Username: `admin`
   - Password: `demo123`
3. Click **Login**
4. View the **Admin Dashboard**
5. Verify metrics:
   - Total Served: 1 (from Step 4)
   - Current Waiting: Shows new queue entries
   - Average Wait Time: Shows calculated time
   - Department breakdown visible

**Expected Result:** Analytics show accurate data from your test queue entries

---

## Database Query Verification

Run these SQL queries to verify data persistence:

### Check queue entries created
```sql
SELECT queue_number, status, generated_at, service_started_at, completed_at 
FROM queue_entries 
WHERE DATE(generated_at) = CURDATE()
ORDER BY generated_at DESC;
```

### Check staff login history (if logging implemented)
```sql
SELECT * FROM staff WHERE staff_id = 'STF001';
```

### View today's analytics
```sql
SELECT 
  COUNT(CASE WHEN status = 'completed' THEN 1 END) as total_served,
  COUNT(CASE WHEN status = 'waiting' THEN 1 END) as waiting,
  AVG(service_duration_seconds) as avg_service_time
FROM queue_entries
WHERE DATE(generated_at) = CURDATE();
```

---

## Multi-User Testing

### Test Concurrent Operations
1. Open 3 browser windows
2. Window 1: Student generating queue numbers
3. Window 2: Staff dashboard serving (STF001)
4. Window 3: Admin analytics viewing
5. Create queue → Serve → Check analytics simultaneously

**Expected Result:** All operations work concurrently without data conflicts

---

## Performance Testing

### Generate Multiple Queues
Create multiple queue entries and test response times:

```bash
# Use a tool like curl to generate 50 queue numbers
for i in {1..50}; do
  curl -X POST http://localhost:3000/api/queue/generate \
    -H "Content-Type: application/json" \
    -d '{"department":"finance"}'
  sleep 0.1
done
```

**Expected Result:**
- All entries created successfully
- Display dashboard updates in real-time
- Analytics calculations complete quickly
- No database locks or timeouts

---

## Troubleshooting Tests

### Problem: "Cannot connect to database"
- Check MySQL is running: `mysql -u root -p -e "SHOW DATABASES;"`
- Verify `.env.local` has correct credentials
- Ensure database name matches: `meru_queue_system`

### Problem: "Staff ID not found"
- Run: `SELECT * FROM staff;` to verify demo data loaded
- Re-run SQL setup: `mysql -u root -p < scripts/create-queue-db.sql`

### Problem: "No queue entries showing"
- Verify queue generation API works: `GET /api/queue/list?department=finance`
- Check browser console for errors
- Verify timestamp: entries from today only should show

### Problem: "Analytics show 0 customers"
- Ensure you completed service for a queue entry
- Check status is "completed": `SELECT status FROM queue_entries WHERE id=X;`
- Verify service_duration_seconds is populated

---

## API Testing (CURL Commands)

### Generate Queue Number
```bash
curl -X POST http://localhost:3000/api/queue/generate \
  -H "Content-Type: application/json" \
  -d '{"department":"finance"}'
```

### Get Queue List
```bash
curl http://localhost:3000/api/queue/list?department=finance
```

### Staff Login
```bash
curl -X POST http://localhost:3000/api/staff/login \
  -H "Content-Type: application/json" \
  -d '{
    "staffId":"STF001",
    "password":"demo123",
    "department":"finance",
    "window":1
  }'
```

### Serve Customer (replace queueId with actual ID)
```bash
curl -X POST http://localhost:3000/api/queue/serve \
  -H "Content-Type: application/json" \
  -d '{
    "queueId":1,
    "staffId":"STF001",
    "window":1,
    "departmentId":1
  }'
```

### Complete Service
```bash
curl -X POST http://localhost:3000/api/queue/complete \
  -H "Content-Type: application/json" \
  -d '{"queueId":1,"serviceTime":5000}'
```

### Get Analytics
```bash
curl http://localhost:3000/api/analytics
```

### Get Display Data
```bash
curl http://localhost:3000/api/display
```

---

## Success Criteria

✅ Student can generate queue numbers
✅ Numbers stored in MySQL database
✅ Staff can log in and see queues
✅ Staff can serve and complete customers
✅ Service times calculated and stored
✅ Display screen shows current numbers
✅ Admin can view analytics with accurate metrics
✅ Multiple concurrent users work without conflicts
✅ Data persists across application restarts

---

## Notes

- Demo password for all test accounts: `demo123`
- Test data is cleared daily (next CURDATE() will start fresh)
- For production, change all demo credentials
- Monitor MySQL error log: `tail -f /var/log/mysql/error.log`
