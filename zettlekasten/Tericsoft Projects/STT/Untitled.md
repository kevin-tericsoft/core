# **STT Backend System: Complete Architectural Analysis**

## **Executive Summary**

This is a **Shuttle Transportation Service (STT)** backend built as a **microservices architecture** using Python FastAPI. The system manages daily shuttle operations including routes, bookings, drivers, vehicles, customers, and real-time tracking across multiple cities. The architecture shows signs of rapid evolution with **both strengths and architectural debt**.

---

#### **Core Business Flows:**

**Customer Flow:**
- Customer searches routes by city
- Books trip with pickup/drop points
- Makes payment (PayU integration)
- Can reschedule, change seats, or cancel
- Real-time tracking via websockets

**Driver Flow:**
- Driver authenticates via OTP
- Views assigned trips
- Updates trip status/waypoints
- Handles SOS alerts

---

## **2. CURRENT ARCHITECTURE**

### **Service Topology**

```
┌─────────────────────────────────────────────────────────────────┐
│                         API GATEWAY LAYER                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Admin BFF   │  │ Customer BFF │  │  Driver BFF  │          │
│  │   :8000      │  │    :8002     │  │    :8001     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
              │              │               │
              └──────────────┼───────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND SERVICES LAYER                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Auth Service │  │Master Service│  │Daily Shuttle │          │
│  │   :8003      │  │   :8004      │  │   Service    │          │
│  │              │  │              │  │   :8005      │          │
│  │ - Users      │  │ - Drivers    │  │ - Routes     │          │
│  │ - Customers  │  │ - Vehicles   │  │ - Trips      │          │
│  │ - Drivers    │  │ - Customers  │  │ - Bookings   │          │
│  │ (Auth only)  │  │ - Promotions │  │ - DailyPlan  │          │
│  │              │  │ - FAQ/Guides │  │ - Tracking   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                                                                  │
│  ┌──────────────┐                                               │
│  │  Websockets  │  (Real-time updates)                          │
│  │   :8006      │                                               │
│  └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
              │              │               │
              └──────────────┼───────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│                       DATABASE LAYER                             │
│  ┌──────────────┐                    ┌──────────────┐          │
│  │  Master DB   │                    │Daily Shuttle │          │
│  │              │                    │     DB       │          │
│  │ - Users      │                    │ - Routes     │          │
│  │ - Drivers    │                    │ - Trips      │          │
│  │ - Vehicles   │                    │ - Bookings   │          │
│  │ - Customers  │                    │ - Payments   │          │
│  │ - Promotions │                    │ - DailyPlan  │          │
│  └──────────────┘                    └──────────────┘          │
│     PostgreSQL                           PostgreSQL             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                       SCHEDULED JOBS                             │
│  - Trip Creation Cron                                            │
│  - Daily Planner Status Updates                                  │
│  - Trip Status Updates                                           │
│  - Reminders                                                     │
└─────────────────────────────────────────────────────────────────┘
```

### **Architecture Pattern: BFF (Backend for Frontend)**

The system uses **3 BFF services** as API gateways:
- **Admin BFF**: For operations/admin portal
- **Customer BFF**: For customer mobile app
- **Driver BFF**: For driver mobile app

**BFF Responsibilities:**
- Authentication middleware (verify tokens via auth-service)
- Request routing to backend services
- Response aggregation (e.g., enriching driver details with city info)
- Client-specific formatting

---

## **3. ARCHITECTURAL ANALYSIS**

### **✅ STRENGTHS**

#### **1. Clear Separation of Concerns (BFF Pattern)**
- Frontend-specific logic isolated in BFFs
- Clean boundaries between user-facing APIs and domain services
- Allows independent scaling of gateways vs. business logic

#### **2. Authentication Centralization**
- Dedicated auth-service for all 3 user types (User, Customer, Driver)
- OTP-based authentication with token management
- Consistent auth pattern across all BFFs

#### **3. Service-Oriented Domain Boundaries**
- **Master Service**: Manages master data (drivers, vehicles, customers, promotions)
- **Daily Shuttle Service**: Handles operational data (trips, bookings, routes)
- Logical separation between "what exists" vs. "what happens"

#### **4. Scheduled Job Infrastructure**
- Dedicated cron-jobs service for batch operations
- Trip generation automation based on daily planners
- Status management for trips and planners

#### **5. Real-time Capabilities**
- WebSocket service for live tracking
- SOS alerts infrastructure
- Trip progress updates

#### **6. Modern Python Stack**
- FastAPI (async support, automatic docs)
- SQLAlchemy ORM
- Pydantic for validation
- Type hints throughout

#### **7. Document Management**
- S3 integration for driver documents
- Presigned URLs for secure access

---

### **❌ CRITICAL PROBLEMS**

#### **1. DATABASE ARCHITECTURE CHAOS** ⚠️ **MOST CRITICAL**

**The Problem:**
The system has **two databases** (`master` and `daily_shuttle`) but with **confused boundaries**:

```python
# session.py - Dual database setup
DB_NAME = os.getenv('DB_NAME', 'daily_shuttle')  # Flexible DB
DATABASE_URL = f"postgresql://.../{DB_NAME}"

# BUT ALSO hardcoded second DB:
DAILY_SHUTTLE_URL = f"postgresql://.../daily_shuttle"  # Always daily_shuttle

engine = create_engine(DATABASE_URL)
daily_shuttle_engine = create_engine(DAILY_SHUTTLE_URL)
```

**Why This is Broken:**
1. **Services access BOTH databases directly** (violates microservices principle)
2. **Duplicate models** across services (e.g., `Driver` model exists in both auth-service and master-service)
3. **Cross-database queries** in business logic (master-service queries daily_shuttle DB)
4. **Unclear database assignment** - What belongs where?

**Evidence from Code:**
```python
# master-service/services/driver.py
def __init__(self, db: AsyncSession, daily_shuttle_db: Optional[Session] = None):
    self.db = db  # Master DB
    self.daily_shuttle_db = daily_shuttle_db  # Also access Daily Shuttle!
```

This is **NOT microservices** - it's a **distributed monolith**.

**The Plan Document Shows This Was Recognized:**
The `.cursor/plans/revert-double-db-architecture-76aa93dd.plan.md` indicates someone tried to fix this by reverting to HTTP-only communication, but it wasn't completed.

---

#### **2. DUPLICATE MODELS ACROSS SERVICES**

Multiple services define the same entities:

| Entity | auth-service | master-service | daily-shuttle-service |
|--------|-------------|----------------|----------------------|
| Driver | ✓ (partial) | ✓ (full) | Referenced by ID |
| Customer | ✓ (full) | ✓ (full) | Referenced by ID |
| Routes | - | ✓ | ✓ |
| DailyPlanner | - | ✓ | ✓ |
| Cities | - | ✓ | ✓ |

**Problems:**
- Schema drift risk (updating one doesn't update others)
- Violates Single Source of Truth (SSOT)
- Confusion about which service "owns" the entity

---

#### **3. INCONSISTENT SERVICE COMMUNICATION**

**Three different patterns exist:**
1. **BFF → Backend**: HTTP via `make_request()` ✅ Correct
2. **Master Service → Daily Shuttle**: **Direct DB access** ❌ Wrong
3. **Services → Auth**: HTTP for token validation ✅ Correct

**No standard:**
- No service mesh
- No API contracts/schemas
- No circuit breakers
- No retry policies
- Manual HTTP client code in each service

---

#### **4. MIXED SYNC/ASYNC PATTERNS**

```python
# Some services use AsyncSession (async DB)
async def get_drivers(self, db: AsyncSession):
    query = select(Driver)
    result = self.db.execute(query)  # But execute is sync!

# Others use Session (sync DB)
def __init__(self, db: Session):
    self.db = db
```

**Problem:** Code claims to be async but uses blocking DB calls, defeating the purpose of async.

---

#### **5. VALIDATION DECORATOR IS CLEVER BUT FRAGILE**

```python
@validate_db([
    {
        'type': 'unique',
        'model': Driver,
        'field': 'email',
        'value': '$email',
        'exclude_id': True
    }
])
async def create_driver(...):
```

**Issues:**
- Magic string syntax (`'$email'`) prone to typos
- No IDE support/autocomplete
- Debugging is difficult
- Mixes concerns (validation + routing)
- Hard to unit test

Better: Use Pydantic validators or dedicated validation layer.

---

#### **6. NO TRANSACTION MANAGEMENT ACROSS SERVICES**

Example: Creating a booking requires:
1. Checking trip capacity (daily-shuttle DB)
2. Reserving seat (daily-shuttle DB)
3. Creating payment record (daily-shuttle DB)
4. Updating customer data (master DB?)

**What happens if step 3 fails?** No rollback mechanism across services.

**Solution needed:** Saga pattern or event-driven architecture.

---

#### **7. AUTHENTICATION IS HALF-CENTRALIZED**

**Good:** Auth-service handles login/OTP
**Bad:** Each BFF reimplements auth middleware
**Ugly:** No API gateway to enforce auth uniformly

```python
# admin-bff/utils/middleware.py
async def auth_middleware(request, call_next):
    # Hardcoded exempt paths
    exempt_paths = ["/admin/auth/request-otp", "/admin/auth/login", "/admin/health"]
```

Every BFF duplicates this logic with different paths.

---

#### **8. ENVIRONMENT CONFIGURATION IS A MESS**

- Each service has `.env` file
- No central config service
- Hardcoded fallback URLs in code:
  ```python
  AUTH_SERVICE_URL = os.getenv('AUTH_SERVICE_URL', 'http://localhost:8001')
  ```
- No secrets management
- S3 credentials stored in env vars

---

#### **9. ERROR HANDLING IS INCONSISTENT**

```python
# Pattern 1: Generic catch-all
except Exception as e:
    raise HTTPException(status_code=500, detail="Failed to retrieve drivers")

# Pattern 2: Re-raise HTTPException
except HTTPException:
    raise

# Pattern 3: Custom error with string
except HTTPException as e:
    return JSONResponse(status_code=e.status_code, content={"detail": e.detail})
```

No:
- Standard error response format
- Error codes
- Logging/monitoring hooks
- Sentry/error tracking

---

#### **10. CRON JOBS RUN STANDALONE (FRAGILE)**

```python
# cron-jobs/jobs/regular_trip_creation.py
if __name__ == "__main__":
    generate_trips()
```

**Problems:**
- Manual orchestration (someone must schedule these)
- No job status tracking
- No failure notifications
- No idempotency guarantees
- Duplicate run risk

**Better:** Use Celery, Temporal, or managed cron (AWS EventBridge).

---

#### **11. WEBSOCKET SERVICE UNDERUTILIZED**

Websockets service exists but:
- Only has test endpoint
- No real-time booking updates
- No driver location streaming
- No trip status broadcasts

Missed opportunity for customer experience.

---

#### **12. NO API VERSIONING**

All endpoints are `/admin/...`, `/shuttle/...` with no version prefix.

**Risk:** Breaking changes require coordinating all clients simultaneously.

---

#### **13. TESTING APPEARS ABSENT**

No test files visible in project structure:
- No unit tests
- No integration tests
- No contract tests between services

---

## **4. DATA MODEL ISSUES**

### **Foreign Key Inconsistencies**

```python
# trips.py
city_id = Column(Integer, ForeignKey("cities.id"))  # FK to cities
vehicle_id = Column(Integer, nullable=True)  # NO FK! Just an int
driver_id = Column(Integer, nullable=True)   # NO FK! Just an int
```

**Problem:** Can reference non-existent drivers/vehicles with no DB-level validation.

**Why?** Because drivers/vehicles live in a different database.

This is **the smoking gun** proving the database split is wrong.

---

### **Duplicate Entity Storage**

```
auth-service DB:     users, customers, drivers (for auth)
master-service DB:   users(?), customers, drivers (full details)
```

**Unclear:**
- Which DB is source of truth?
- How are they kept in sync?
- What if auth-service driver email differs from master-service?

---

### **Booking/Payment Split Confusion**

```python
# bookings.py
class Booking(Base):
    customer_pass_id = Column(Integer, ForeignKey('pass_manager.id'))
    # payment = relationship("Payment", back_populates="booking", uselist=False)  # COMMENTED OUT
```

Payment relationship exists but is commented. Why?

---

## **5. RECOMMENDED REDESIGN**

### **Option A: Event-Driven Microservices (RECOMMENDED)**

```
┌────────────────────────────────────────────────────────────┐
│                     API GATEWAY (Kong/Envoy)               │
│  - Unified auth enforcement                                │
│  - Rate limiting, routing                                  │
└────────────────────────────────────────────────────────────┘
                             ↓
┌────────────────────────────────────────────────────────────┐
│                    DOMAIN SERVICES                         │
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  User Mgmt   │  │  Fleet Mgmt  │  │  Trip Mgmt   │    │
│  │              │  │              │  │              │    │
│  │ - Users      │  │ - Drivers    │  │ - Routes     │    │
│  │ - Customers  │  │ - Vehicles   │  │ - Trips      │    │
│  │ - Auth       │  │ - Documents  │  │ - Bookings   │    │
│  │              │  │              │  │ - Tracking   │    │
│  │ Own DB       │  │ Own DB       │  │ Own DB       │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│         │                  │                  │           │
│         └──────────────────┼──────────────────┘           │
│                            ↓                               │
│               ┌────────────────────────┐                   │
│               │   Event Bus (Kafka)    │                   │
│               │  - UserCreated         │                   │
│               │  - DriverAssigned      │                   │
│               │  - BookingConfirmed    │                   │
│               └────────────────────────┘                   │
└────────────────────────────────────────────────────────────┘
```

**Key Changes:**

1. **Single DB per service** - No cross-service DB access
2. **Event bus** - Services publish events, others subscribe
3. **Eventual consistency** - Accept delays for data propagation
4. **Saga orchestration** - For multi-step transactions
5. **API Gateway** - Unified entry point

**Example Flow: Driver Deactivation**
```
1. Fleet Mgmt Service: Deactivate driver request
2. Fleet Mgmt: Publish DriverDeactivateRequested event
3. Trip Mgmt: Listen, check active trips
4. Trip Mgmt: Publish DriverActiveTripsChecked(count=2) event
5. Fleet Mgmt: Reject deactivation if count > 0
6. Fleet Mgmt: Publish DriverDeactivated event (if approved)
7. User Mgmt: Listen, disable auth
```

---

### **Option B: Modular Monolith (SIMPLER STARTING POINT)**

If microservices complexity is too much:

```
┌────────────────────────────────────────────────────────────┐
│              Single FastAPI Application                     │
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  auth/       │  │  fleet/      │  │  trips/      │    │
│  │  - routes    │  │  - routes    │  │  - routes    │    │
│  │  - services  │  │  - services  │  │  - services  │    │
│  │  - models    │  │  - models    │  │  - models    │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                            │
│                  Single PostgreSQL DB                      │
│                  - All tables                              │
│                  - Real foreign keys                       │
│                  - ACID transactions                       │
└────────────────────────────────────────────────────────────┘
```

**Pros:**
- Simple deployment
- Real transactions
- Easy local development
- Fast queries (no network hops)

**Cons:**
- Harder to scale independently
- Shared database coupling
- Deployment requires full system restart

**When to choose:** If traffic < 10K requests/day, team < 10 people.

---

### **Option C: Fix Current Architecture (INCREMENTAL)**

If rewrite isn't feasible, prioritize these fixes:

**Phase 1: Database Boundaries (CRITICAL)**
1. ✅ Complete the revert plan in `.cursor/plans/revert-double-db-architecture-76aa93dd.plan.md`
2. Remove duplicate models
3. Master-service calls Daily-shuttle via HTTP only
4. Define clear data ownership:
   - **Master DB**: users, customers, drivers, vehicles, promotions, FAQs
   - **Daily Shuttle DB**: routes, trips, bookings, payments, planners

**Phase 2: Service Communication**
5. Create shared `common/services/http_client.py` with:
   - Retry logic
   - Circuit breaker
   - Standard error handling
   - Logging/tracing
6. Replace all BFF service clients with shared client

**Phase 3: Authentication**
7. Add API Gateway (Kong/Tyk) in front of all services
8. Move auth middleware to gateway
9. Remove auth logic from BFFs

**Phase 4: Data Consistency**
10. Add outbox pattern for cross-service data changes
11. Implement idempotency keys for payments
12. Add saga coordinator for multi-step operations

**Phase 5: Observability**
13. Add OpenTelemetry tracing
14. Centralized logging (ELK/Loki)
15. Metrics (Prometheus)
16. Error tracking (Sentry)

---

## **6. SPECIFIC RECOMMENDATIONS**

### **Immediate (Do This Week)**

1. **Complete database decoupling** - Follow the revert plan
2. **Add health checks** to all services
3. **Add basic logging** to track errors
4. **Document API contracts** (OpenAPI/Swagger)

### **Short-term (Do This Month)**

5. **Add integration tests** for critical flows (booking, payment)
6. **Implement proper async** - Use `await` with asyncpg driver
7. **Standardize error responses**
8. **Add API versioning** (`/v1/admin/...`)
9. **Move secrets to vault** (AWS Secrets Manager)

### **Medium-term (Do This Quarter)**

10. **Add API Gateway** (Kong/AWS API Gateway)
11. **Implement event bus** (Kafka/RabbitMQ)
12. **Migrate cron jobs** to Celery
13. **Add monitoring** (Prometheus + Grafana)
14. **Add WebSocket features** (real-time updates)

### **Long-term (Do This Year)**

15. **Saga pattern** for distributed transactions
16. **CQRS** for read-heavy operations (trip search)
17. **Cache layer** (Redis) for frequently accessed data
18. **GraphQL** for mobile clients (optional)

---

## **7. PROS & CONS SUMMARY**

### **What Works ✅**
- FastAPI is a solid choice for Python microservices
- BFF pattern is appropriate for multi-client apps
- Domain separation (master vs. operational data) is conceptually correct
- Authentication centralization is good
- S3 for documents is industry-standard
- ORM approach (SQLAlchemy) is maintainable

### **What Doesn't Work ❌**
- Database architecture violates microservices principles
- Duplicate models cause maintenance burden
- No transaction management for distributed operations
- Mixed sync/async undermines performance benefits
- Cron jobs are fragile and unmonitored
- No testing strategy
- No API versioning
- Poor error handling standardization
- Missing observability (logs, metrics, traces)

### **Technical Debt Score: 7/10 (High)**

**Breakdown:**
- Architecture: 8/10 (dual DB access, no gateway)
- Code Quality: 5/10 (decent patterns, but inconsistent)
- Testing: 10/10 (none visible)
- Observability: 9/10 (minimal logging)
- Security: 6/10 (auth exists but weak boundary enforcement)

---

## **8. FINAL VERDICT**

### **The Good News:**
The **domain model is well-understood** and the **service boundaries are mostly sensible**. The team clearly understands shuttle operations and has captured the business logic well.

### **The Bad News:**
The system is **architecturally inconsistent** - it tries to be microservices but violates key principles (database per service, communication via APIs). This creates **the worst of both worlds**: monolith coupling + distributed system complexity.

### **The Recommendation:**
**Choose one:**

**A. Go Full Microservices** (if team > 10, traffic > 10K/day)
- Complete database decoupling
- Add event bus
- Implement sagas
- Add API gateway
- Invest in observability

**B. Embrace the Monolith** (if team < 10, traffic < 10K/day)
- Merge services into single app
- Single database
- Simple transactions
- Faster development
- Scale later when needed

**C. Fix Incrementally** (if rewrites are off the table)
- Follow the phased plan above
- Prioritize database decoupling
- Add testing and monitoring
- Improve over 6-12 months

---

**The current architecture is salvageable but needs disciplined refactoring.** The team should decide: microservices or monolith? Then commit fully to that direction. The hybrid approach causes more pain than either extreme would.


- [ ] bus start (trip start)
- [ ] next stop onboarding
- [ ] trip_reminder
- [x] support chat
- [ ] next stop getting down
- [ ] Driver must be notified if a trip is canceled (including Auto Canceled).