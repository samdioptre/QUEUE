# Queue Management System - Database Schema Documentation

## Overview
The system uses MySQL to persist all queue data, user information, and analytics. This ensures data survives application restarts and enables multi-window/multi-staff operations.

---

## Tables

### 1. Departments
Stores the different service departments in the institution.

```sql
departments
├── id (INT, PRIMARY KEY)
├── name (VARCHAR) - Unique department name
├── description (TEXT)
├── service_windows (INT) - Number of service counters
└── created_at (TIMESTAMP)
```

**Data:**
- Finance (3 windows)
- Admissions (3 windows)
- ICT Support (2 windows)

---

### 2. Queue Entries
The core table storing all queue numbers and their status throughout the day.

```sql
queue_entries
├── id (INT, PRIMARY KEY, AUTO_INCREMENT)
├── queue_number (VARCHAR, UNIQUE) - e.g., "FINANCE-123456"
├── department_id (INT, FOREIGN KEY → departments)
├── status (ENUM) - waiting | serving | completed | cancelled
├── generated_at (TIMESTAMP)
├── service_started_at (TIMESTAMP, NULLABLE)
├── completed_at (TIMESTAMP, NULLABLE)
├── service_duration_seconds (INT)
├── window_number (INT) - Which counter is serving
├── INDEX: department_id
├── INDEX: status
└── INDEX: generated_at
```

**Status Flow:**
```
Generated (waiting) → Served (serving) → Completed (completed)
                   ↘ Cancelled (cancelled) [if student leaves]
```

**Key Metrics Derived:**
- Wait time = `service_started_at - generated_at`
- Service time = `service_duration_seconds`
- Total time = `completed_at - generated_at`

---

### 3. Staff
Stores staff member accounts for authentication and window assignment.

```sql
staff
├── id (INT, PRIMARY KEY)
├── staff_id (VARCHAR, UNIQUE) - Login ID (e.g., "STF001")
├── password_hash (VARCHAR)
├── full_name (VARCHAR)
├── department_id (INT, FOREIGN KEY → departments)
├── window_number (INT) - Assigned counter
├── is_active (BOOLEAN)
├── created_at (TIMESTAMP)
└── INDEX: staff_id
```

**Demo Staff:**
| staff_id | Name | Department | Window |
|----------|------|------------|--------|
| STF001 | John Kipchoge | Finance | 1 |
| STF002 | Sarah Kipchoge | Finance | 2 |
| STF003 | Michael Kipchoge | Admissions | 1 |
| STF004 | Grace Kipchoge | ICT Support | 1 |

All demo passwords: `demo123`

---

### 4. Admin Users
Stores admin/manager accounts for analytics and reporting.

```sql
admin_users
├── id (INT, PRIMARY KEY)
├── username (VARCHAR, UNIQUE) - Login username
├── password_hash (VARCHAR)
├── full_name (VARCHAR)
├── is_active (BOOLEAN)
├── created_at (TIMESTAMP)
└── INDEX: username
```

**Demo Admin:**
- Username: `admin`
- Password: `demo123`
- Name: System Administrator

---

### 5. Sessions
Tracks active user sessions (for enhanced security in production).

```sql
sessions
├── id (INT, PRIMARY KEY)
├── session_token (VARCHAR, UNIQUE)
├── user_type (ENUM) - staff | admin
├── user_id (INT)
├── expires_at (TIMESTAMP)
├── created_at (TIMESTAMP)
├── INDEX: session_token
└── INDEX: expires_at
```

---

### 6. Queue Logs
Daily aggregated metrics for performance reporting.

```sql
queue_logs
├── id (INT, PRIMARY KEY)
├── department_id (INT, FOREIGN KEY → departments)
├── date (DATE)
├── total_served (INT)
├── average_wait_time_seconds (INT)
├── peak_queue_size (INT)
├── created_at (TIMESTAMP)
├── UNIQUE: (department_id, date)
└── INDEX: date
```

---

## Key Queries

### Get Current Queue for a Department
```sql
SELECT queue_number, status, generated_at, service_started_at
FROM queue_entries
WHERE department_id = 1 AND generated_at >= DATE_SUB(NOW(), INTERVAL 1 DAY)
ORDER BY CASE 
  WHEN status = 'waiting' THEN 0
  WHEN status = 'serving' THEN 1
  WHEN status = 'completed' THEN 2
END, generated_at ASC;
```

### Calculate Average Wait Time
```sql
SELECT AVG(TIMESTAMPDIFF(SECOND, generated_at, service_started_at)) as avg_wait_seconds
FROM queue_entries
WHERE status IN ('completed', 'serving') 
AND service_started_at IS NOT NULL
AND DATE(generated_at) = CURDATE();
```

### Get Daily Statistics by Department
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

### Get Currently Serving Numbers (For Display)
```sql
SELECT d.name, qe.queue_number, qe.window_number
FROM queue_entries qe
JOIN departments d ON qe.department_id = d.id
WHERE qe.status = 'serving' 
AND DATE(qe.generated_at) = CURDATE()
ORDER BY qe.service_started_at DESC;
```

---

## Indexes for Performance

All tables include strategic indexes:
- `queue_entries(department_id)` - Fast department filtering
- `queue_entries(status)` - Fast status filtering
- `queue_entries(generated_at)` - Fast date range queries
- `staff(staff_id)` - Fast authentication lookup
- `admin_users(username)` - Fast authentication lookup
- `sessions(session_token)` - Fast session validation
- `sessions(expires_at)` - Fast session cleanup

---

## Data Flow

```
1. Student generates queue number
   ↓
   INSERT into queue_entries (status='waiting')

2. Staff takes "Serve" action
   ↓
   UPDATE queue_entries SET status='serving', service_started_at=NOW()

3. Staff completes service
   ↓
   UPDATE queue_entries SET status='completed', completed_at=NOW()

4. Analytics dashboard queries data
   ↓
   SELECT, aggregate by department and time
```

---

## Storage & Scalability

**Current Setup:** ~1000 queue entries per day per department
- **Daily:** ~3000 entries
- **Monthly:** ~60,000 entries
- **Annual:** ~730,000 entries

**Approximate Storage:**
- Each entry: ~200 bytes
- Annual storage: ~150 MB (before backups)

**Retention Recommendation:**
- Keep live data: 90 days
- Archive older data to `queue_logs` for analytics
- Clean up: `DELETE FROM queue_entries WHERE generated_at < DATE_SUB(NOW(), INTERVAL 90 DAY)`

---

## Backup Strategy

### Daily Backup
```bash
mysqldump -u root -p meru_queue_system > backup_$(date +%Y%m%d).sql
```

### Restore from Backup
```bash
mysql -u root -p meru_queue_system < backup_20250205.sql
```

---

## Future Enhancements

1. **Partitioning** - Partition queue_entries by month for better query performance
2. **Replication** - Set up MySQL replication for high availability
3. **Monitoring** - Add slow query logs for optimization
4. **Analytics** - Create materialized views for common reports
5. **API Caching** - Cache display data with Redis for high-frequency access
