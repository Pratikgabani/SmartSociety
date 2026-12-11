# 🏢 ResiHub (SmartSociety) — Interview Preparation Notes

> **Live Demo**: [https://resi-hub.onrender.com](https://resi-hub.onrender.com)
> **GitHub**: [Pratikgabani/SmartSociety](https://github.com/Pratikgabani/SmartSociety)
> **Team**: [@Pratikgabani](https://github.com/Pratikgabani) & [@Nisarg-dev](https://github.com/Nisarg-dev)
> **Built During**: 2nd Year, Computer Engineering

---

## 1. 🎯 Project Overview (Elevator Pitch)

> **ResiHub** is a full-stack MERN web application that digitizes residential society/apartment management. It provides a unified platform for **residents**, **admins**, and **security guards** to manage daily operations like maintenance payments (via Stripe), visitor tracking, amenity bookings, complaint management, event planning, polls/voting, and notice broadcasting — all with role-based access control, email notifications, and live payment updates via SSE.

### One-liner for interviews:
> "I built a production-grade society management system using the MERN stack with Stripe payment integration, role-based access control for 3 user types, OTP-based email verification, Google OAuth, real-time SSE payment streams, and deployed it on Render."

---

## 2. 🛠️ Tech Stack (Know Every Library's Purpose)

### Frontend
| Technology | Purpose |
|---|---|
| **React 18** | UI library with component-based architecture |
| **Vite** | Build tool and dev server (faster than CRA) |
| **React Router DOM v7** | Client-side routing with nested routes |
| **Tailwind CSS v3** | Utility-first CSS framework |
| **Axios** | HTTP client for API calls (with `withCredentials: true`) |
| **Stripe React SDK** (`@stripe/react-stripe-js`) | Embedded payment elements |
| **@react-oauth/google** | Google OAuth login flow |
| **Recharts** | Data visualization (admin dashboards) |
| **Framer Motion** | Animations and micro-interactions |
| **React Hot Toast** | Toast notifications |
| **Lucide React / React Icons** | Icon libraries |
| **React Spinners** | Loading indicators (HashLoader) |
| **Yup** | Form validation schema |
| **ShadCN UI + Radix UI** | Accessible, headless UI primitives |
| **ExcelJS + FileSaver** | Client-side export to Excel |
| **date-fns** | Date formatting and manipulation |

### Backend
| Technology | Purpose |
|---|---|
| **Node.js + Express.js** | Server framework |
| **MongoDB + Mongoose** | NoSQL database with ODM |
| **JWT (jsonwebtoken)** | Access & Refresh token authentication |
| **bcrypt** | Password hashing (10 salt rounds) |
| **Stripe** | Payment processing (PaymentIntents API + Webhooks) |
| **Multer** | Multipart file upload handling (disk storage) |
| **Cloudinary** | Cloud image hosting (complaint proofs) |
| **Nodemailer** | Transactional emails (OTP, visitor alerts, notices, refunds) |
| **Helmet** | Security HTTP headers |
| **express-mongo-sanitize** | NoSQL injection prevention |
| **xss-clean** | Cross-site scripting prevention |
| **hpp** | HTTP parameter pollution prevention |
| **express-rate-limit** | Rate limiting (global 100/15min, auth 5/15min) |
| **cookie-parser** | Parse JWT cookies from requests |
| **cors** | Cross-Origin Resource Sharing configuration |
| **googleapis** | Google OAuth2 server-side token exchange |

### Deployment
| Service | Purpose |
|---|---|
| **Render** | Full-stack hosting (backend API + frontend static build) |

---

## 3. 🏗️ Architecture & Project Structure

### High-Level Architecture
```
┌─────────────────┐       HTTPS/REST API       ┌─────────────────────┐
│  React Frontend │ ◄─────────────────────────► │  Express.js Backend │
│  (Vite + TW)    │     JWT in HttpOnly Cookies │                     │
│  SocietyHub/    │                             │  backend/           │
└────────┬────────┘                             └──────────┬──────────┘
         │                                                  │
         │ Stripe Elements                                  ├── MongoDB Atlas
         ▼                                                  ├── Cloudinary (images)
┌──────────────┐                                            ├── Gmail SMTP (emails)
│ Stripe API   │◄── Webhooks ──────────────────────────────►│
└──────────────┘                                            └── Google OAuth2
```

### Backend Folder Structure
```
backend/
├── index.js              # Entry point – connects DB, starts server
├── app.js                # Express app config – middleware chain, routes
├── constants.js          # DB_NAME constant
├── db/index.js           # MongoDB connection via Mongoose
├── models/               # 17 Mongoose schemas
│   ├── user.models.js
│   ├── security.models.js
│   ├── societyDetail.models.js
│   ├── payment.models.js
│   ├── purchase.models.js
│   ├── booking.models.js
│   ├── bookingOrder.models.js
│   ├── event.models.js
│   ├── eventOrder.models.js
│   ├── complain.models.js
│   ├── poll.models.js
│   ├── notice.models.js
│   ├── visitor.models.js
│   ├── venue.models.js
│   ├── otp.models.js
│   ├── order.model.js
│   └── refundRequest.models.js
├── controllers/          # 15 controller files (business logic)
├── routes/               # 15 route files (RESTful endpoints)
├── middlewares/
│   ├── auth.middlewares.js       # JWT verification
│   ├── multer.middlewares.js     # File upload config
│   ├── rateLimit.middlewares.js  # Rate limiting
│   └── error.middlewares.js      # Global error handler
└── utils/
    ├── ApiError.js         # Custom error class
    ├── ApiResponse.js      # Standardized response class
    ├── asyncHandler.js     # Async error wrapper
    ├── cloudinary.js       # Upload/delete image utilities
    ├── mailer.js           # 6 email templates (OTP, reset, notice, visitor, refund, contact)
    └── googleConfig.js     # OAuth2 client setup
```

### Frontend Structure
```
SocietyHub/src/
├── main.jsx                # Root with routing (createBrowserRouter)
├── Layout.jsx              # Sidebar + Outlet layout shell
├── RequireAuth.jsx         # Auth guard (redirects to /login if unauthenticated)
├── api.js                  # Axios instance for Google Auth endpoint
├── context/
│   ├── UserContext.js      # React.createContext()
│   └── UserContextProvider.jsx  # Fetches current user role on mount
└── components/             # 21+ feature directories
    ├── Login/              # Login + Google OAuth
    ├── Register/           # Multi-step registration with OTP
    ├── dashboard/          # Role-based dashboard
    ├── Payment/            # Maintenance payment management
    ├── Buy/                # Stripe checkout (Payment, Event, Booking)
    ├── Event/              # Event CRUD + participation tracking
    ├── Booking/            # Venue booking system
    ├── Complaint/          # Complaint filing with image upload
    ├── polls/              # Society polls/voting
    ├── Notice/             # Admin notice broadcasting
    ├── visitor/            # Visitor entry tracking
    ├── Security/           # Security guard registration
    ├── Profile/            # User profile management
    ├── RefundAdmin/        # Admin refund review dashboard
    ├── Purchases/          # Payment history
    ├── SideBar/            # Navigation sidebar
    ├── OrgLanding/         # Public landing page
    └── PageNotFound/       # 404 page
```

---

## 4. 🗄️ Database Design (17 Collections)

### Core Entity-Relationship Diagram (Simplified)
```mermaid
erDiagram
    SocietyDetail ||--o{ User : "has many"
    SocietyDetail ||--o{ Security : "has many"
    User ||--o{ Complain : "files"
    User ||--o{ Booking : "creates"
    User ||--o{ Poll : "votes on"
    User ||--o{ Payment : "pays"
    User ||--o{ Purchase : "has"
    User ||--o{ EventOrder : "has"
    User ||--o{ BookingOrder : "has"
    User ||--o{ RefundRequest : "requests"
    Event ||--o{ EventOrder : "has"
    Booking ||--o{ BookingOrder : "has"
    Venue ||--o{ Booking : "booked for"
```

### Key Schema Designs

#### User Model (Multi-role)
```javascript
{
  block: String,              // Building block
  houseNo: String,            // House/flat number
  password: String,           // bcrypt hashed
  societyId: String,          // Links to SocietyDetail (indexed)
  email: String,
  role: { enum: ["user", "admin", "security"] },
  rolePass: String,           // Admin pass validation on register
  name: String,
  phoneNo: String,
  phoneNo2: String,           // Optional secondary phone
  refreshToken: String        // JWT refresh token stored in DB
}
```

> **Key design decisions**:
> - `societyId` is a **string index** (not ObjectId ref) — used as a partition key to scope ALL queries by society
> - `rolePass` is validated against `SocietyDetail.adminPass` during registration — prevents unauthorized admin creation
> - Passwords use `pre("save")` hook with bcrypt (10 rounds)
> - Access/refresh tokens use instance methods on the schema

#### OTP Model (with MongoDB TTL)
```javascript
{
  email: { unique: true, lowercase: true },
  otp: String,
  pendingData: Object,     // Stores full registration data temporarily
  attempts: Number,         // Max 3 before deletion
  isVerified: Boolean,
  createdAt: { expires: 300 }  // TTL index: auto-deletes after 5 minutes
}
```
> **Why this matters**: Uses MongoDB's native TTL index for automatic OTP expiry — no cron jobs needed.

#### Payment + Purchase (Split Table Design)
- **Payment**: The invoice/bill (created by admin) with `paidBy: [ObjectId]` array tracking who has paid
- **Purchase**: Individual payment record per user with `paymentIntentId` for Stripe reconciliation
- **Why split**: Separates the "bill" from individual "receipts" — allows admin view of all bills while users see their own payments

#### Poll Model (Embedded Voting)
```javascript
{
  question: String,
  options: [{
    option: String,
    votes: Number,
    percent: Number,        // Pre-computed percentage
    voting: [ObjectId]      // Who voted for this option
  }],
  totalVotes: Number,
  voters: [ObjectId],       // All voters (for quick lookup)
  isClosed: Boolean
}
```
> **Why embedded**: Avoids N+1 queries; voting logic reads and writes within a single document.

---

## 5. 🔐 Authentication & Authorization (Deep Dive)

### Authentication Flow
```
Registration:
  1. User fills form → POST /api/v1/users/send-otp
  2. Server validates all fields + society exists + no duplicate email/house
  3. Generates 6-digit OTP → stores in OTP collection with pendingData
  4. Sends OTP via Nodemailer → Gmail SMTP
  5. User enters OTP → POST /api/v1/users/verify-otp
  6. Server validates (max 3 attempts, 30s cooldown)
  7. After verify → POST /api/v1/users/complete-registration
  8. Server reads verified OTP doc → creates User → deletes OTP doc

Login:
  1. POST /api/v1/users/login
  2. Checks User collection || Security collection
  3. bcrypt.compare(password, hash)
  4. Generates accessToken (short-lived) + refreshToken (long-lived)
  5. Stores refreshToken in DB
  6. Sets both as HttpOnly, Secure, SameSite=None cookies

Google OAuth:
  1. Frontend uses @react-oauth/google → gets auth code
  2. Sends code to GET /auth/google?code=...
  3. Backend exchanges code for tokens via googleapis
  4. Fetches user email from Google API
  5. Finds existing user by email → generates JWT tokens
  6. NOTE: Google login only works for pre-registered users
```

### Token Architecture
| Token | Payload | Expiry | Storage |
|---|---|---|---|
| **Access Token** | `{ _id, email, role }` | Short (configurable via env) | HttpOnly cookie |
| **Refresh Token** | `{ _id }` | Long (configurable via env) | HttpOnly cookie + DB |

### JWT Verification Middleware
```javascript
// Checks cookies first, then Authorization header
const token = req.cookies?.accessToken || req.header("Authorization")?.replace("Bearer ", "");
// Checks both User and Security collections
const user = await User.findById(decoded._id) || await Security.findById(decoded._id);
req.user = user; // Attaches to request
```

### Role-Based Access Control (3 Roles)

| Feature | User (Resident) | Admin | Security |
|---|---|---|---|
| View Dashboard | ✅ | ✅ (with admin data) | ❌ |
| Manage Payments | Pay only | Create/Edit/Delete/View all | ❌ |
| File Complaints | ✅ (own only) | ✅ (resolve/toggle) | ❌ |
| Book Venues | ✅ | ✅ (create/delete venues) | ❌ |
| Events | View + Pay | Full CRUD | ❌ |
| Polls | Vote | Create/Close/Delete | ❌ |
| Notices | View | Create/Delete | ❌ |
| Visitor Mgmt | View own visitors | ❌ | Full CRUD (entry/exit) |
| Refund Requests | Submit | Approve/Reject | ❌ |

---

## 6. 💳 Stripe Payment Integration (Very Important for Interviews)

### Payment Flow (3 Types)
```
                        ┌──────────────────────┐
User clicks "Pay" ──►   │  POST /api/payPayment │  Creates Stripe PaymentIntent
                        │  with idempotencyKey   │  Returns client_secret
                        └──────────┬───────────┘
                                   │
                        ┌──────────▼───────────┐
Frontend Stripe UI ──►  │  stripe.confirmPayment │  User enters card details
                        │  (Stripe Elements)     │
                        └──────────┬───────────┘
                                   │
                        ┌──────────▼───────────┐
Stripe Server ──────►   │  POST /api/webhook    │  stripe-signature verified
                        │  (raw body required!) │
                        └──────────┬───────────┘
                                   │
                        ┌──────────▼───────────┐
Backend handles ────►   │  handleXxxSuccess()   │  Creates Purchase/Order record
                        │  SSE notification     │  Updates Payment.paidBy
                        └──────────────────────┘
```

### Key Implementation Details

1. **Idempotency Keys**: `payPayment-${userId}-${paymentId}` — prevents duplicate PaymentIntents on retries or StrictMode double-renders

2. **Webhook is registered BEFORE `express.json()`** — Stripe requires raw body for signature verification:
   ```javascript
   app.post("/api/v1/payment/webhook", express.raw({ type: "application/json" }), stripeWebhook);
   // THEN
   app.use(express.json({ limit: "16kb" }));
   ```

3. **Webhook handles 4 event types**:
   - `payment_intent.succeeded` → routes to maintenance/booking/event handlers via `metadata.kind`
   - `charge.succeeded` → fallback handler (same logic)
   - `payment_intent.payment_failed` → logs error
   - `charge.refunded` → updates order status, removes user from event readyList, sends refund email

4. **Server-Sent Events (SSE)** for real-time payment updates:
   ```javascript
   const paymentStreams = new Map(); // Map<societyId, Set<res>>
   // Broadcasts payment success to all connected admin clients in that society
   ```

5. **Refund Policy (Business Logic)**:
   - ≤ 24 hours since payment → **Automatic instant refund** via Stripe API
   - \> 24 hours → **Creates RefundRequest** for admin manual review → emails admins
   - Admin can Approve (triggers Stripe refund) or Reject (with notes)
   - Self-refund prevention: admin cannot approve their own refund

---

## 7. 🔒 Security Measures

| Measure | Implementation |
|---|---|
| **Helmet** | Sets 11+ security HTTP headers (CSP, HSTS, etc.) |
| **NoSQL Injection Prevention** | `express-mongo-sanitize` strips `$` and `.` from inputs |
| **XSS Prevention** | `xss-clean` sanitizes user input |
| **Parameter Pollution** | `hpp` prevents duplicate query params |
| **Rate Limiting** | Global: 100 req/15min, Auth routes: 5 req/15min |
| **Password Hashing** | bcrypt with 10 salt rounds |
| **HttpOnly Cookies** | Tokens not accessible via JavaScript |
| **Secure + SameSite=None** | Required for cross-origin cookie sharing |
| **CORS** | Locked to production origin with credentials |
| **OTP Brute-force** | Max 3 attempts before OTP deletion, 30s cooldown |
| **TTL Auto-expiry** | OTP docs auto-delete after 5 minutes (MongoDB TTL index) |
| **Input Validation** | Server-side field checks in every controller |

---

## 8. 📧 Email System (Nodemailer)

Six distinct email templates using **Gmail SMTP** with App Password:

| Email Type | Trigger | Recipients |
|---|---|---|
| **OTP Verification** | User registration | Registering user |
| **Password Reset OTP** | Forgot password request | Requesting user |
| **Refund Review** | Refund request (>24hr) | All society admins |
| **Refund Processed** | Stripe `charge.refunded` webhook | User who paid |
| **Notice Broadcast** | Admin creates notice | All society members (BCC) |
| **Visitor Arrival** | Security logs visitor | House owner(s) (BCC) |
| **Contact Form** | Landing page enquiry | ResiHub team email |

> **Design note**: All emails use fire-and-forget pattern (`.catch(console.error)`) to not block the main response.

---

## 9. 📁 File Upload Pipeline

```
User selects image → Multer (disk storage) → public/temp/
                                                    │
                                              Cloudinary SDK
                                              upload(localPath)
                                                    │
                                              ┌─────▼──────┐
                                              │ Cloudinary  │
                                              │ CDN URL     │
                                              └─────┬──────┘
                                                    │
                                              fs.unlinkSync(localPath)
                                              (cleanup temp file)
                                                    │
                                              Store URL in MongoDB
```

> Used in: **Complaint system** — residents can attach proof images to complaints.

---

## 10. ⚛️ Frontend Architecture

### State Management
- **React Context API** (`UserContext`) for global auth state
- `rolee` state tracks current user role (user/admin/security)
- `loading` state prevents flash of login page during auth check

### Route Protection
```jsx
<Route element={<RequireAuth />}>    {/* Checks rolee from context */}
  <Route path="Layout" element={<Layout />}>
    <Route index element={<Dashboard />} />
    {/* All protected routes nested here */}
  </Route>
</Route>
```

### Performance Optimizations
1. **Code Splitting with `React.lazy()`** — 15+ components are lazily loaded
2. **Suspense fallback** with animated "Loading Module..." text
3. **`lean()` on all Mongoose queries** — returns plain JS objects instead of Mongoose documents (50-80% faster reads)
4. **Pagination** on payment listings (server-side skip/limit)
5. **`.select()` on queries** — only fetch needed fields, exclude `__v`, `updatedAt`, `password`, `refreshToken`

### Key Frontend Patterns
- **Axios with `withCredentials: true`** — sends cookies with every request
- **Environment variables** via `import.meta.env.VITE_*` (Vite convention)
- **Google OAuth wrapper component** wrapping Login with `GoogleOAuthProvider`
- **Stripe Elements** wrapping payment pages for PCI compliance

---

## 11. 📡 API Design

### RESTful Convention
All API routes follow: `/api/v1/{resource}/{action}`

### Sample API Routes
```
POST   /api/v1/users/login
POST   /api/v1/users/register
POST   /api/v1/users/logout
POST   /api/v1/users/send-otp
POST   /api/v1/users/verify-otp
POST   /api/v1/users/complete-registration
POST   /api/v1/users/forgot-password
GET    /api/v1/users/currentUser
PATCH  /api/v1/users/updateAccountDetails

GET    /api/v1/payment
POST   /api/v1/payment
POST   /api/v1/payment/webhook          (Stripe, raw body)
POST   /api/v1/payment/pay/:paymentId
GET    /api/v1/payment/stream            (SSE)

POST   /api/v1/booking
GET    /api/v1/booking
DELETE /api/v1/booking/:bookingId
POST   /api/v1/booking/pay/:bookingId

POST   /api/v1/events
GET    /api/v1/events
PUT    /api/v1/events/:id
DELETE /api/v1/events/:id
POST   /api/v1/events/pay/:eventId

POST   /api/v1/complain               (with multer upload)
GET    /api/v1/complain
PATCH  /api/v1/complain/:complainId    (toggle resolved)

POST   /api/v1/polls
GET    /api/v1/polls
PATCH  /api/v1/polls/:pollId/:optionId  (vote/unvote)

POST   /api/v1/refunds/:id/refund
GET    /api/v1/refunds/pending
POST   /api/v1/refunds/:id/approve
POST   /api/v1/refunds/:id/reject
```

### Standardized Response Format
```javascript
// Success
{ statusCode: 200, data: {...}, message: "Success", success: true }

// Error
{ statusCode: 400, data: null, message: "Error msg", success: false, errors: [] }
```

---

## 12. 🔑 Utility Patterns (Know How to Explain)

### asyncHandler (Higher-Order Function)
```javascript
const asyncHandler = (requestHandler) => {
    return (req, res, next) => {
        Promise.resolve(requestHandler(req, res, next)).catch((err) => next(err));
    }
}
```
> **Why**: Eliminates repetitive try-catch blocks in every controller. Any thrown error automatically passes to Express error middleware.

### ApiError (Custom Error Class)
```javascript
class ApiError extends Error {
    constructor(statusCode, message, errors = [], stack = "") {
        super(message);
        this.statusCode = statusCode;
        this.success = false;
        this.errors = errors;
    }
}
```
> **Why**: Standardizes error responses across the entire app. Extends native `Error` for proper stack traces.

### ApiResponse (Standardized Success)
```javascript
class ApiResponse {
    constructor(statusCode, data, message = "Success") {
        this.statusCode = statusCode;
        this.data = data;
        this.message = message;
        this.success = statusCode < 400;
    }
}
```

---

## 13. 🚢 Deployment Details

- **Platform**: Render (web service)
- **Frontend**: Built with `vite build` → served as static files
- **Backend**: Node.js service with `nodemon` in dev
- **Database**: MongoDB Atlas (cloud)
- **Images**: Cloudinary CDN
- **Emails**: Gmail SMTP with App Password
- **Environment Variables**: `.env` files with `dotenv` (never committed to git)

---

## 14. ❓ Common Interview Questions & Answers

### Architecture & Design

**Q: Why did you choose the MERN stack?**
> MongoDB's flexible schema let us iterate fast on 17 models without migrations. Express + Node gave us a lightweight, non-blocking server. React's component model let us build 21+ reusable UI modules. The shared JavaScript across the stack reduced context switching.

**Q: How is your project structured?**
> We follow an MVC-like pattern — Models define schemas, Controllers hold business logic, Routes map endpoints. We use utility classes (ApiError, ApiResponse, asyncHandler) to keep controllers clean. The frontend is component-based with React Context for global state and React Router for nested routing with auth guards.

**Q: Why MongoDB instead of a relational database?**
> Our data model has nested/embedded documents (poll options with voting arrays, event readyUsers, complaint proofs) that would require complex joins in SQL. MongoDB's document model fits naturally. We also benefit from the TTL index on OTPs for automatic expiry.

**Q: How do you handle multi-tenancy (multiple societies)?**
> Every model has a `societyId` field (indexed). Every query filters by `req.user.societyId` to ensure data isolation between societies. A society's admin pass and security pass are validated during registration to prevent unauthorized role escalation.

---

### Authentication

**Q: Explain your authentication flow.**
> We use dual JWT tokens — a short-lived access token with user ID, email, and role in the payload, and a long-lived refresh token stored both as an HttpOnly cookie and in the database. The auth middleware checks cookies first, then the Authorization header, verifies the JWT, and queries both User and Security collections to find the user. Refresh tokens can be rotated without re-login.

**Q: Why HttpOnly cookies instead of localStorage?**
> HttpOnly cookies cannot be accessed by JavaScript, making them immune to XSS attacks. Combined with `Secure` (HTTPS only) and `SameSite=None` (for cross-origin), they're the most secure way to store tokens in a web app.

**Q: How does your OTP system prevent abuse?**
> Three defenses: (1) Rate limiting — max 5 requests per 15 minutes on auth routes, (2) 30-second cooldown between OTP sends, (3) Max 3 verification attempts before the OTP is deleted. Plus MongoDB's TTL index auto-deletes OTP documents after 5 minutes.

**Q: How does Google OAuth work in your app?**
> The flow is: Frontend gets an authorization code from Google → sends it to our backend → backend exchanges the code for tokens using `googleapis` → fetches user email → looks up our User collection → if found, generates our own JWT tokens. Google OAuth is login-only; users must register manually first to set up their society, role, and house details.

---

### Payments

**Q: How did you integrate Stripe?**
> We use Stripe's PaymentIntents API. The backend creates a PaymentIntent with amount and metadata, returns the `client_secret` to the frontend. The React frontend uses Stripe Elements (PCI-compliant hosted fields) to collect card details and confirm payment. We verify payment success via Stripe Webhooks, not client-side callbacks, for security.

**Q: Why webhooks instead of client-side payment confirmation?**
> Client-side can be spoofed. Webhooks are server-to-server calls signed with a secret. We verify the `stripe-signature` header using `stripe.webhooks.constructEvent()`. This ensures payment records are only created when Stripe confirms actual payment success.

**Q: What is the idempotency key and why do you use it?**
> It's a unique string (`payPayment-${userId}-${paymentId}`) sent with each PaymentIntent creation. If the same request is retried (network issues, React StrictMode double-renders), Stripe returns the same PaymentIntent instead of creating a duplicate, preventing double charges.

**Q: Why is the webhook route registered before `express.json()`?**
> Stripe webhook signature verification requires the raw request body. `express.json()` parses the body into a JavaScript object, which changes the bytes. So we register the webhook route with `express.raw()` before the JSON parser middleware.

**Q: How does your refund system work?**
> Two-tier policy: If the payment was made within 24 hours, we trigger an automatic Stripe refund via API. If older than 24 hours, we create a `RefundRequest` record and email all society admins for manual review. Admins can approve (triggers refund) or reject (with notes). An admin cannot approve their own refund. The final `charge.refunded` webhook updates order statuses and sends confirmation email to the user.

**Q: What is SSE and how do you use it?**
> Server-Sent Events (SSE) is a one-way real-time communication from server to client over HTTP. We maintain a `Map<societyId, Set<res>>` in memory. When a webhook confirms payment, we broadcast to all connected admin clients in that society so their dashboard updates live without polling.

---

### Security

**Q: What security measures have you implemented?**
> (1) Helmet for security headers, (2) express-mongo-sanitize to strip `$` operators from input — prevents NoSQL injection like `{"email": {"$gt": ""}}`, (3) xss-clean sanitizes HTML/script tags, (4) hpp prevents parameter pollution, (5) Rate limiting (100 global, 5 on auth routes), (6) bcrypt with 10 salt rounds, (7) HttpOnly+Secure cookies, (8) CORS locked to production origin, (9) Server-side validation on all inputs.

**Q: How do you prevent unauthorized admin registration?**
> The `SocietyDetail` collection stores an `adminPass` per society. During registration, if role is "admin", we validate the provided `rolePass` against `SocietyDetail.adminPass`. Only someone who knows the admin password (shared privately by society management) can register as admin.

---

### Database

**Q: What indexing strategy do you use?**
> We index: `societyId` on User (partition queries), `email` on OTP (unique), `isResolved` + `societyId` on Complain (filtered queries), `status` on RefundRequest (admin dashboard). The OTP collection uses a TTL index on `createdAt` for automatic 5-minute expiry.

**Q: How do you handle data relationships?**
> Mix of references and embedding. User references are ObjectId with `.populate()` for complaints (need user details), payments (need payer details), events (need attendee details). Poll voting is embedded (all options + votes within one document) to avoid multiple queries during vote operations.

**Q: What is `lean()` and why do you use it everywhere?**
> `lean()` returns plain JavaScript objects instead of Mongoose document instances. This skips hydration (adding getters, setters, save method, etc.), making read queries 50-80% faster. We use it on all GET endpoints where we don't need to call `.save()` on the result.

---

### Frontend

**Q: How do you handle protected routes?**
> We have a `RequireAuth` component that reads `rolee` from React Context. On app mount, `UserContextProvider` makes a GET request to `/api/v1/users/currentUser` (with cookies). If authenticated, `rolee` is set to the user's role. The `RequireAuth` wrapper renders `<Outlet />` if authenticated, or `<Navigate to="/login" />` if not. A loading state prevents flash of redirect during the auth check.

**Q: How did you implement code splitting?**
> We use `React.lazy()` with a custom `Load()` HOC that wraps each lazy component in `<Suspense>` with a loading fallback. 15+ components are lazily loaded, meaning they're bundled as separate JS chunks and downloaded only when the user navigates to that route.

**Q: How do you handle form validation?**
> We use `Yup` schemas for frontend validation and manual checks on the backend. Every controller validates required fields and throws `ApiError(400, "...")` with descriptive messages. This dual validation ensures security even if the frontend is bypassed.

---

### Collaboration & Process

**Q: How did you collaborate with your teammate?**
> We used Git with separate branches, frequent merges, and GitHub as the central repository. We divided work by feature modules (I primarily worked on [your specific features]). We tested features independently before merging to main.

**Q: What challenges did you face?**
> Key challenges:
> 1. **CORS with cookies**: Getting cross-origin cookies to work required `SameSite=None`, `Secure`, and correct CORS config with `credentials: true`.
> 2. **Stripe webhook ordering**: Webhook with raw body must be registered before `express.json()` middleware.
> 3. **Cloudinary cleanup**: We had to ensure `fs.unlinkSync()` runs in both success and error paths to prevent temp file buildup.
> 4. **OTP race conditions**: We added 30-second cooldowns and used `findOneAndUpdate` with upsert to prevent duplicate OTP documents.

**Q: What would you improve if you had more time?**
> (1) Add WebSocket for bidirectional real-time (chat feature), (2) Implement proper role-based middleware instead of checking `req.user.role` in controllers, (3) Add unit tests with Jest, (4) Use Redis for session/OTP storage instead of MongoDB, (5) Add pagination to more endpoints, (6) Implement image compression before Cloudinary upload, (7) Add proper logging with Winston.

---

## 15. 🧠 Key Concepts to Revise

- [ ] **JWT access vs refresh tokens** — why two tokens, rotation strategy
- [ ] **bcrypt salt rounds** — why 10, how hashing works
- [ ] **MongoDB TTL index** — how `expires` on OTP schema works
- [ ] **Stripe PaymentIntents API** — client_secret, webhook flow, idempotency
- [ ] **Express middleware order** — why order matters (raw body before JSON parser)
- [ ] **React Context API** — when to use vs Redux, provider pattern
- [ ] **React.lazy + Suspense** — code splitting benefits
- [ ] **CORS** — what it is, why `credentials: true` is needed, preflight requests
- [ ] **HttpOnly cookies** — XSS protection, vs localStorage
- [ ] **REST API design** — resource naming, HTTP methods, status codes
- [ ] **Mongoose populate vs aggregate** — when to use each
- [ ] **SSE vs WebSocket** — one-way vs bidirectional, when to use each
- [ ] **Higher-Order Functions** — asyncHandler pattern
- [ ] **Multer disk storage** — file handling, temp cleanup
- [ ] **Nodemailer** — Gmail App Password, SMTP config
