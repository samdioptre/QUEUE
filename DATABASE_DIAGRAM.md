# Queue Management System - Database Diagram

## Complete Database Structure

```
meru_queue_system
│
├─── DEPARTMENTS
│    ├─ id (PK)
│    ├─ name
│    ├─ description
│    ├─ service_windows
│    └─ created_at
│
├─── QUEUE_ENTRIES
│    ├─ id (PK)
│    ├─ queue_number
│    ├─ department_id (FK → departments)
│    ├─ status (waiting/serving/completed/cancelled)
│    ├─ generated_at
│    ├─ service_started_at
│    ├─ completed_at
│    ├─ service_duration_seconds
│    └─ window_number
│
├─── STAFF
│    ├─ id (PK)
│    ├─ staff_id (UK)
│    ├─ password_hash
│    ├─ full_name
│    ├─ department_id (FK → departments)
│    ├─ window_number
│    ├─ is_active
│    └─ created_at
│
├─── ADMIN_USERS
│    ├─ id (PK)
│    ├─ username (UK)
│    ├─ password_hash
│    ├─ full_name
│    ├─ is_active
│    └─ created_at
│
├─── SESSIONS
│    ├─ id (PK)
│    ├─ session_token (UK)
│    ├─ user_type (staff/admin)
│    ├─ user_id
│    ├─ expires_at
│    └─ created_at
│
└─── QUEUE_LOGS
     ├─ id (PK)
     ├─ department_id (FK → departments)
     ├─ date
     ├─ total_served
     ├─ average_wait_time_seconds
     ├─ peak_queue_size
     └─ created_at
```

---

## Entity Relationship Diagram

```
┌──────────────────┐
│   DEPARTMENTS    │
├──────────────────┤
│ id (PK)          │◄──────────────┐
│ name             │               │
│ description      │               │
│ service_windows  │               │
│ created_at       │               │
└──────────────────┘               │
         △                         │
         │                         │
         │ 1                       │ 1
         │        Many             │
         │                         │
    ┌────┴──────────────────┐      │
    │   QUEUE_ENTRIES       │      │
    ├───────────────────────┤      │
    │ id (PK)               │      │
    │ queue_number (UK)     │      │
    │ department_id (FK)    │──────┤
    │ status                │      │
    │ generated_at          │      │
    │ service_started_at    │      │
    │ completed_at          │      │
    │ service_duration_secs │      │
    │ window_number         │      │
    └───────────────────────┘      │
                                   │
                                   │
    ┌─────────────────────┐        │
    │      STAFF          │        │
    ├─────────────────────┤        │
    │ id (PK)             │        │
    │ staff_id (UK)       │        │
    │ password_hash       │        │
    │ full_name           │        │
    │ department_id (FK)  │────────┘
    │ window_number       │
    │ is_active           │
    │ created_at          │
    └─────────────────────┘
           △
           │
           │
    ┌──────┴──────────────┐
    │    SESSIONS         │
    ├─────────────────────┤
    │ id (PK)             │
    │ session_token (UK)  │
    │ user_type           │
    │ user_id             │
    │ expires_at          │
    │ created_at          │
    └─────────────────────┘
    
    
    ┌─────────────────────┐
    │   ADMIN_USERS       │
    ├─────────────────────┤
    │ id (PK)             │
    │ username (UK)       │
    │ password_hash       │
    │ full_name           │
    │ is_active           │
    │ created_at          │
    └─────────────────────┘
           △
           │
           │
    ┌──────┴──────────────────┐
    │    SESSIONS (admin)     │
    └─────────────────────────┘


    ┌──────────────────────┐
    │   QUEUE_LOGS         │
    ├──────────────────────┤
    │ id (PK)              │
    │ department_id (FK)   │──────→ DEPARTMENTS
    │ date (UK)            │
    │ total_served         │
    │ avg_wait_time_secs   │
    │ peak_queue_size      │
    │ created_at           │
    └──────────────────────┘
```

---

## Data Relationships

### Queue Flow
```
Student → Generate Queue Number → QUEUE_ENTRIES (status: waiting)
                                        ↓
Staff Serves Customer → Update QUEUE_ENTRIES (status: serving)
                                        ↓
Service Complete → Update QUEUE_ENTRIES (status: completed, service_duration)
                                        ↓
Analytics → QUEUE_LOGS (daily summaries)
```

### Authentication Flow
```
Staff Login → STAFF (verify credentials) → Create SESSION → Serve Customers
                                               ↓
                                          QUEUE_ENTRIES (update status)

Admin Login → ADMIN_USERS (verify) → Create SESSION → View QUEUE_LOGS
                                           ↓
                                      QUEUE_ENTRIES (analytics)
```

---

## Sample Data

### DEPARTMENTS
```
| id | name         | description                           | service_windows |
|----|--------------|---------------------------------------|-----------------|
| 1  | Finance      | Fees payment, financial aid, billing | 3               |
| 2  | Admissions   | Student registration, enrollment     | 3               |
| 3  | ICT Support  | Technical support, IT assistance     | 2               |
```

### STAFF
```
| id | staff_id | full_name          | department_id | window_number |
|----|----------|-------------------|---------------|---------------|
| 1  | STF001   | John Kipchoge     | 1             | 1             |
| 2  | STF002   | Sarah Kipchoge    | 1             | 2             |
| 3  | STF003   | Michael Kipchoge  | 2             | 1             |
| 4  | STF004   | Grace Kipchoge    | 3             | 1             |
```

### ADMIN_USERS
```
| id | username | full_name              |
|----|----------|------------------------|
| 1  | admin    | System Administrator   |
```

---

## Indexes for Performance

```sql
-- Queue Entries Indexes
INDEX idx_department ON queue_entries(department_id)
INDEX idx_status ON queue_entries(status)
INDEX idx_generated_at ON queue_entries(generated_at)

-- Staff Indexes
INDEX idx_staff_id ON staff(staff_id)

-- Admin Indexes
INDEX idx_username ON admin_users(username)

-- Sessions Indexes
INDEX idx_session_token ON sessions(session_token)
INDEX idx_expires_at ON sessions(expires_at)

-- Queue Logs Indexes
INDEX idx_date ON queue_logs(date)
UNIQUE KEY unique_log ON queue_logs(department_id, date)
```

---

## Query Examples

### Get Current Queue for Finance Department
```sql
SELECT queue_number, status, generated_at 
FROM queue_entries 
WHERE department_id = 1 
  AND status IN ('waiting', 'serving')
ORDER BY generated_at ASC;
```

### Calculate Average Wait Time Today
```sql
SELECT 
  AVG(TIMESTAMPDIFF(SECOND, generated_at, service_started_at)) as avg_wait_seconds
FROM queue_entries
WHERE DATE(generated_at) = CURDATE()
  AND status IN ('completed', 'serving')
  AND service_started_at IS NOT NULL;
```

### Get Daily Analytics
```sql
SELECT 
  d.name,
  COUNT(CASE WHEN qe.status = 'completed' THEN 1 END) as total_served,
  COUNT(CASE WHEN qe.status = 'waiting' THEN 1 END) as currently_waiting,
  AVG(qe.service_duration_seconds) as avg_service_time
FROM departments d
LEFT JOIN queue_entries qe ON d.id = qe.department_id 
  AND DATE(qe.generated_at) = CURDATE()
GROUP BY d.id, d.name;
```

### Get Serving Status Per Window
```sql
SELECT 
  window_number, 
  queue_number, 
  TIMESTAMPDIFF(MINUTE, service_started_at, NOW()) as minutes_serving
FROM queue_entries
WHERE status = 'serving'
ORDER BY window_number;
```

---

## Backup and Recovery

### Backup Database
```bash
mysqldump -u root -p meru_queue_system > backup_$(date +%Y%m%d_%H%M%S).sql
```

### Restore Database
```bash
mysql -u root -p meru_queue_system < backup_file.sql
```

---

## Storage Capacity

Estimated storage based on 1000 queue entries per day:

```
QUEUE_ENTRIES (1000/day × 365 = 365,000/year)
├─ Per row: ~150 bytes
├─ Annual: ~55 MB
└─ 5-year: ~275 MB

QUEUE_LOGS (3 entries/day × 365 = 1,095/year)
├─ Per row: ~50 bytes
├─ Annual: ~55 KB
└─ 5-year: ~275 KB

Total for 5 years: ~275-300 MB (very manageable)
```

---

## Maintenance Tasks

### Weekly
```sql
-- Cleanup old sessions (older than 30 days)
DELETE FROM sessions WHERE expires_at < DATE_SUB(NOW(), INTERVAL 30 DAY);
```

### Monthly
```sql
-- Generate monthly summary
INSERT INTO queue_logs (department_id, date, total_served, average_wait_time_seconds, peak_queue_size)
SELECT 
  d.id,
  CURDATE(),
  COUNT(*),
  AVG(TIMESTAMPDIFF(SECOND, generated_at, service_started_at)),
  MAX(queue_size)
FROM departments d
LEFT JOIN queue_entries qe ON d.id = qe.department_id
GROUP BY d.id;
```

### Quarterly
```sql
-- Optimize tables
OPTIMIZE TABLE queue_entries;
OPTIMIZE TABLE queue_logs;
OPTIMIZE TABLE staff;
```

---

## Security Notes

- ✅ All passwords should be properly hashed (bcrypt recommended)
- ✅ Use SSL/TLS for database connections in production
- ✅ Implement user account lockout after failed attempts
- ✅ Regular backups (daily recommended)
- ✅ Restrict database user permissions (principle of least privilege)
- ✅ Enable query logging for audit trails
- ✅ Implement rate limiting on API endpoints

---

**Database Status:** ✅ Production Ready
**Last Updated:** 2026-02-05
