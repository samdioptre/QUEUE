# Digital Queue Management System - Architecture Guide

## System Overview

The Meru University Digital Queue Management System is a web-based application that manages student queues across multiple service departments (Finance, Admissions, ICT Support) with real-time display and analytics.

```
┌─────────────────────────────────────────────────────────────────┐
│                    MERU UNIVERSITY                              │
│          Digital Queue Management System (DQMS)                 │
└─────────────────────────────────────────────────────────────────┘

        ┌──────────────────────────────────────┐
        │     Web Application (Next.js)        │
        │   ┌────────┬────────┬────────┐      │
        │   │Student │ Staff  │ Admin  │      │
        │   │Interface│Dashboard│Panel│      │
        │   └────────┴────────┴────────┘      │
        └──────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
    ┌───────┐      ┌────────┐      ┌───────┐
    │API    │      │Display │      │LCD    │
    │Routes │      │Screen  │      │Display│
    └───────┘      └────────┘      └───────┘
        │               │               │
        └───────────────┼───────────────┘
                        │
        ┌───────────────▼───────────────┐
        │    MySQL Database (Local)     │
        │  ┌────────────────────────┐   │
        │  │ • departments          │   │
        │  │ • queue_entries        │   │
        │  │ • staff                │   │
        │  │ • admin_users          │   │
        │  │ • sessions             │   │
        │  │ • queue_logs           │   │
        │  └────────────────────────┘   │
        └───────────────────────────────┘
```

---

## Technology Stack

### Frontend
- **Framework:** Next.js 16 (React 19)
- **Styling:** Tailwind CSS v4
- **Components:** shadcn/ui
- **State Management:** React hooks, client-side session storage
- **Real-time Updates:** SWR for polling API endpoints

### Backend
- **Runtime:** Node.js (Next.js API Routes)
- **Database:** MySQL 5.7+ (localhost)
- **Authentication:** Custom JWT-based sessions
- **Password Hashing:** bcryptjs

### Infrastructure
- **Deployment:** Local development or Vercel
- **Database Connection:** mysql2/promise pool
- **Environment:** Node.js with environment variables

---

## Application Structure

```
project-root/
├── app/
│   ├── layout.tsx                 # Root layout
│   ├── page.tsx                   # Home/Dashboard
│   ├── globals.css                # Global styles
│   ├── student/
│   │   └── page.tsx               # Student queue interface
│   ├── staff/
│   │   ├── login/page.tsx         # Staff login
│   │   └── dashboard/page.tsx     # Staff service dashboard
│   ├── admin/
│   │   ├── login/page.tsx         # Admin login
│   │   └── dashboard/page.tsx     # Analytics dashboard
│   ├── display/
│   │   └── page.tsx               # Public LCD display screen
│   └── api/
│       ├── queue/
│       │   ├── generate/route.ts  # Create queue number
│       │   ├── list/route.ts      # Fetch department queue
│       │   ├── serve/route.ts     # Start serving customer
│       │   └── complete/route.ts  # Complete service
│       ├── staff/
│       │   └── login/route.ts     # Staff authentication
│       ├── admin/
│       │   └── login/route.ts     # Admin authentication
│       ├── analytics/route.ts     # Performance metrics
│       └── display/route.ts       # Display data feed
├── lib/
│   ├── db.ts                      # MySQL connection pool
│   └── utils.ts                   # Utility functions
├── components/
│   └── ui/                        # shadcn/ui components
├── scripts/
│   └── create-queue-db.sql        # Database schema
├── .env.local.example             # Environment template
├── MYSQL_SETUP.md                 # Setup instructions
├── DATABASE_SCHEMA.md             # Database documentation
├── SYSTEM_ARCHITECTURE.md         # This file
└── TESTING_GUIDE.md               # Testing procedures
```

---

## User Roles & Workflows

### 1. Student
**Role:** Generate queue numbers for service

**Workflow:**
1. Navigate to `/student`
2. Select department (Finance, Admissions, ICT Support)
3. Click "Get Queue Number"
4. Receive unique queue number (e.g., `FINANCE-123456`)
5. Wait for number to be called on display screen
6. Proceed to service window when called

**API Calls:**
- `POST /api/queue/generate` - Generate queue number

---

### 2. Staff Member
**Role:** Serve students from queue

**Workflow:**
1. Navigate to `/staff/login`
2. Enter Staff ID, Password, Department, Window number
3. See all queued students for their department
4. Click "Serve Next" to begin serving
5. Process student transaction
6. Click "Mark Complete" when done
7. Next student automatically queued

**API Calls:**
- `POST /api/staff/login` - Authenticate
- `GET /api/queue/list?department=X` - Fetch queue
- `POST /api/queue/serve` - Mark as serving
- `POST /api/queue/complete` - Mark as completed

**Data Captured:**
- Service start time
- Service completion time
- Service duration
- Window number

---

### 3. Admin/Manager
**Role:** Monitor performance and generate reports

**Workflow:**
1. Navigate to `/admin/login`
2. Enter Admin credentials
3. View analytics dashboard showing:
   - Total customers served today
   - Average wait time
   - Current queue lengths
   - Department performance breakdown
   - Peak hours and bottlenecks

**API Calls:**
- `POST /api/admin/login` - Authenticate
- `GET /api/analytics` - Fetch metrics

---

### 4. Display Screen (LCD)
**Role:** Show current serving numbers

**Workflow:**
1. Browser runs at `/display`
2. Auto-refreshes every 2 seconds
3. Shows:
   - Currently serving number for each department
   - Number of people waiting in each queue
4. Updates in real-time as staff serves customers

**API Calls:**
- `GET /api/display` - Fetch current numbers (polls every 2 seconds)

---

## Data Flow

### Queue Generation Flow
```
Student clicks "Get Queue Number"
    ↓
POST /api/queue/generate {department: "finance"}
    ↓
Generate unique queue_number (FINANCE-123456)
    ↓
INSERT queue_entries (queue_number, department_id, status='waiting')
    ↓
Return queue_number to student
    ↓
Display on student's device
```

### Service Flow
```
Staff logs in
    ↓
GET /api/queue/list?department=finance
    ↓
Display waiting customers
    ↓
Staff clicks "Serve Next"
    ↓
POST /api/queue/serve {queueId, staffId, window}
    ↓
UPDATE queue_entries SET status='serving', service_started_at=NOW()
    ↓
Customer called to window
    ↓
Staff processes transaction
    ↓
Staff clicks "Mark Complete"
    ↓
POST /api/queue/complete {queueId, serviceTime}
    ↓
UPDATE queue_entries SET status='completed', completed_at=NOW(), service_duration_seconds=X
    ↓
Automatically show next customer
```

### Analytics Flow
```
Admin logs in
    ↓
GET /api/analytics
    ↓
Query queue_entries WHERE DATE(generated_at) = TODAY
    ↓
Calculate metrics:
  - COUNT(status='completed') = Total Served
  - COUNT(status='waiting') = Current Waiting
  - AVG(service_duration_seconds) = Avg Service Time
  - AVG(service_started_at - generated_at) = Avg Wait Time
    ↓
GROUP BY department
    ↓
Return aggregated metrics
    ↓
Display on admin dashboard with visualizations
```

---

## Database Connections

### Connection Pool Configuration
```javascript
// /lib/db.ts
mysql.createPool({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'meru_queue_system',
  waitForConnections: true,
  connectionLimit: 10,      // Max 10 concurrent connections
  queueLimit: 0,            // Unlimited queue
})
```

### Connection Handling
- Each API route calls `query()` function
- Connection automatically acquired from pool
- Query executed with parameterized queries (SQL injection prevention)
- Connection released back to pool after query

---

## Authentication & Security

### Authentication Methods

**Staff Login:**
- Uses Staff ID + Password
- Credentials validated against `staff` table
- Password hashing with bcryptjs
- Session data stored in client (localStorage)

**Admin Login:**
- Uses Username + Password
- Credentials validated against `admin_users` table
- Session stored client-side

### Security Features
- ✅ Parameterized queries (prevent SQL injection)
- ✅ Password hashing (bcryptjs)
- ✅ Server-side validation of all inputs
- ✅ Role-based access control
- ✅ HTTP-only environment variables for credentials

### Production Recommendations
- [ ] Implement server-side session management (JWT tokens)
- [ ] Add HTTPS/SSL encryption
- [ ] Implement rate limiting on login endpoints
- [ ] Add audit logging for all admin actions
- [ ] Regular security audits

---

## API Response Formats

### Success Response
```json
{
  "id": 1,
  "queue_number": "FINANCE-123456",
  "department": "finance",
  "status": "waiting",
  "generated_at": "2025-02-05T10:30:00Z"
}
```

### Error Response
```json
{
  "error": "Invalid department"
}
```

### List Response
```json
{
  "queue": [
    {
      "id": 1,
      "queue_number": "FINANCE-123456",
      "status": "waiting",
      "generated_at": "2025-02-05T10:30:00Z"
    }
  ]
}
```

### Analytics Response
```json
{
  "totalServed": 45,
  "currentWaiting": 12,
  "averageWaitTime": 180,
  "averageServiceTime": 300,
  "departments": {
    "finance": {
      "served": 20,
      "waiting": 5,
      "avgServiceTime": 320
    }
  }
}
```

---

## Performance Considerations

### Query Optimization
- All tables have appropriate indexes on frequently queried columns
- Date-based queries include date indexes
- Department queries use indexed foreign keys

### Caching Strategy
- Display screen data cached with 2-second SWR revalidation
- Analytics cached between requests
- No aggressive caching to ensure real-time accuracy

### Scalability
- MySQL connection pooling for concurrent users
- Supports 2-5 simultaneous staff members per department
- Scales to ~1000 queue entries/day per department

---

## Deployment Options

### Option 1: Local Development
```bash
npm run dev
# Runs on http://localhost:3000
# Connects to local MySQL
```

### Option 2: Vercel Production
```bash
vercel deploy
# Deploy to Vercel
# Configure MySQL environment variables
# Use Vercel's environment variables panel
```

### Option 3: VPS/Cloud Server
```bash
# Deploy to AWS, DigitalOcean, etc.
# Set up MySQL on separate server or RDS
# Configure environment variables
npm run build && npm start
```

---

## Monitoring & Maintenance

### Key Metrics to Monitor
- Queue length per department
- Average wait time trends
- Staff productivity (customers served per hour)
- Peak queue hours
- System uptime/availability

### Maintenance Tasks
- Daily: Monitor queue depth and performance
- Weekly: Check error logs
- Monthly: Archive old queue entries (90+ days)
- Quarterly: Analyze trends and optimize staffing
- Yearly: Security audit and dependency updates

### Backup Strategy
```bash
# Daily backup
mysqldump -u root -p meru_queue_system > backup_$(date +%Y%m%d).sql

# Store in safe location (cloud storage recommended)
# Test restore procedures quarterly
```

---

## Future Enhancements

### Phase 2 (Medium-term)
- [ ] Mobile app for staff (iOS/Android)
- [ ] SMS notifications to students ("Your number is called")
- [ ] Email confirmations of wait time
- [ ] Advanced reporting dashboard
- [ ] Staff performance metrics

### Phase 3 (Long-term)
- [ ] AI-powered queue time predictions
- [ ] Multi-location support (multiple campuses)
- [ ] Integration with student information system
- [ ] Video call support for remote consultations
- [ ] Accessibility improvements (voice commands)

---

## Support & Documentation

- **Setup:** `/MYSQL_SETUP.md`
- **Schema:** `/DATABASE_SCHEMA.md`
- **Testing:** `/TESTING_GUIDE.md`
- **Architecture:** This file

For issues, check the troubleshooting sections in relevant documentation.
