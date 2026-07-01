# System Architecture Documentation

## 📐 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    MOBILE APPLICATION                        │
│              (React Native + Expo + Axios)                   │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ Auth     │ │ Notes    │ │ Flash    │ │ Quiz     │        │
│  │ Screens  │ │ Screens  │ │ Cards    │ │ Screens  │        │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘        │
│       └──────────────────────────────────────┘              │
│                      │                                       │
│            Axios HTTP Client                                 │
│            + JWT Authentication                              │
│            + AsyncStorage (tokens)                           │
└────────────────────┬─────────────────────────────────────────┘
                     │
                REST API (JSON)
         ┌───────────┴───────────┐
         │                       │
    HTTP │                       │ HTTPS (Production)
         │                       │
┌────────▼────────────────────────────────────────────────────┐
│          BACKEND SERVER (Node.js + Express.js)              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              MIDDLEWARE STACK                        │   │
│  │  ┌─────────────────────────────────────────────────┐ │   │
│  │  │ 1. Helmet.js (Security Headers)                │ │   │
│  │  │ 2. CORS (Whitelist Validation)                 │ │   │
│  │  │ 3. express.json() (Body Parser)                │ │   │
│  │  │ 4. Rate Limiting (express-rate-limit)          │ │   │
│  │  │ 5. Authentication (JWT Verification)           │ │   │
│  │  │ 6. Input Validation (express-validator)        │ │   │
│  │  │ 7. Error Handler (Centralized)                 │ │   │
│  │  └─────────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              ROUTE CONTROLLERS                       │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌──────────────┐   │   │
│  │  │ Auth        │ │ Notes       │ │ Flashcards   │   │   │
│  │  │ Controller  │ │ Controller  │ │ Controller   │   │   │
│  │  └─────────────┘ └─────────────┘ └──────────────┘   │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌──────────────┐   │   │
│  │  │ Quiz        │ │ Performance │ │ Study Plan   │   │   │
│  │  │ Controller  │ │ Controller  │ │ Controller   │   │   │
│  │  └─────────────┘ └─────────────┘ └──────────────┘   │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │ Resource Controller (File Upload)            │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         EXTERNAL INTEGRATIONS                        │   │
│  │  ┌──────────────────┐ ┌──────────────────────────┐   │   │
│  │  │ Multer (File)    │ │ Groq API (AI/LLM)        │   │   │
│  │  │ Upload)          │ │ (Flashcard & Quiz Gen)   │   │   │
│  │  └──────────────────┘ └──────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────┬─────────────────────────────────────────┘
                     │
        ┌────────────┴──────────────┐
        │                           │
     MongoDB                     Groq API
     (Mongoose)              (LLaMA 3.3-70B)
        │                           │
┌───────▼──────────────┐   ┌───────▼──────────────┐
│  MongoDB Atlas       │   │  Groq Cloud Service  │
│  (Cloud Database)    │   │  (LLM Inference)     │
│                      │   │                      │
│ ✓ User              │   │ ✓ Flashcard Gen     │
│ ✓ Notes             │   │ ✓ Quiz Generation   │
│ ✓ Flashcards        │   │ ✓ Answer Grading    │
│ ✓ Quizzes           │   │                      │
│ ✓ Performance       │   │                      │
│ ✓ StudyPlans        │   │                      │
│ ✓ Resources         │   │                      │
└────────────────────┘   └────────────────────┘
```

---

## 🔄 Request Flow Diagram

### Authentication Flow

```
┌─────────────┐
│  User App   │
└──────┬──────┘
       │
       │ 1. POST /api/auth/register
       │    {name, email, password}
       ▼
┌──────────────────────┐
│  Backend Server      │
│  ┌────────────────┐  │
│  │ Auth Controller│  │
│  └────────┬───────┘  │
│           │          │
│  2. Hash password    │
│  3. Create User      │
│  4. Generate JWT     │
└───────────┬──────────┘
            │
            │ 5. Return token
            ▼
      ┌──────────┐
      │ JWT Token│
      └──────────┘
            │
            │ 6. Store in AsyncStorage
            ▼
┌─────────────────────┐
│  Mobile App         │
│  AsyncStorage       │
│  { token: "..." }   │
└─────────────────────┘
```

### Protected Request Flow

```
┌──────────────────────────────┐
│  Mobile App                  │
│  GET /api/notes?page=1       │
│  Header: {                   │
│    Authorization: "Bearer <token>"
│  }                           │
└───────────────┬──────────────┘
                │
┌───────────────▼──────────────────────┐
│  Backend - Auth Middleware           │
│  1. Extract token from header        │
│  2. Verify JWT signature & expiry    │
│  3. Decode userId from token         │
│  4. Attach user to request (req.user)│
│  5. Call next middleware             │
└───────────────┬──────────────────────┘
                │
┌───────────────▼──────────────────────┐
│  Backend - Notes Controller          │
│  1. Get all notes WHERE userId = ... │
│  2. Apply pagination                 │
│  3. Apply filtering/sorting          │
│  4. Execute Mongoose query with      │
│     database indexes                 │
└───────────────┬──────────────────────┘
                │
┌───────────────▼──────────────────────┐
│  MongoDB Query                       │
│  db.notes.find({                     │
│    userId: ObjectId("...")           │
│  })                                  │
│  .skip(0)                            │
│  .limit(20)                          │
│  .sort({createdAt: -1})              │
└───────────────┬──────────────────────┘
                │
┌───────────────▼──────────────────────┐
│  Database Results                    │
│  [                                   │
│    { _id, title, content, ... },    │
│    { _id, title, content, ... }     │
│  ]                                   │
└───────────────┬──────────────────────┘
                │
┌───────────────▼──────────────────────┐
│  Backend Response                    │
│  {                                   │
│    success: true,                    │
│    data: [...],                      │
│    pagination: {                     │
│      total: 50,                      │
│      pages: 3,                       │
│      currentPage: 1,                 │
│      pageSize: 20                    │
│    }                                 │
│  }                                   │
└───────────────┬──────────────────────┘
                │
                ▼
        ┌──────────────┐
        │  Mobile App  │
        │  Display     │
        │  Notes List  │
        └──────────────┘
```

---

## 🤖 AI Integration Flow (Flashcard Generation Example)

```
┌─────────────────────────────────┐
│  Mobile App                     │
│  POST /api/flashcards/generate  │
│  :noteId?count=10               │
└──────────────┬──────────────────┘
               │
┌──────────────▼────────────────────────┐
│  Backend - Flashcard Controller       │
│  1. Fetch Note content from MongoDB   │
│  2. Send to Groq API with prompt:     │
│     "Generate 10 flashcards from..."  │
└──────────────┬────────────────────────┘
               │
     ┌─────────┴──────────────┐
     │                        │
     ▼                        ▼
┌────────────────┐      ┌──────────────┐
│ Groq API       │      │ LLaMA Model  │
│ Cloud Service  │─────▶│ Processing   │
│ (HTTP Request) │      │              │
└────────────────┘      └──────────────┘
                              │
                    ┌─────────▼─────────┐
                    │ Generate JSON:    │
                    │ [                 │
                    │   {               │
                    │    term: "...",   │
                    │    definition:... │
                    │   }               │
                    │ ]                 │
                    └─────────┬─────────┘
                              │
┌─────────────────────────────▼────────────┐
│  Backend - Safe JSON Parsing            │
│  try {                                   │
│    1. Validate response structure       │
│    2. Verify array format               │
│    3. Check required fields             │
│    4. Parse JSON safely                 │
│  } catch(error) {                       │
│    Return 422 error to client          │
│  }                                       │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│  MongoDB - Save Flashcards             │
│  db.flashcards.insertMany([            │
│    {                                     │
│      noteId: ObjectId("..."),           │
│      userId: ObjectId("..."),           │
│      term: "...",                       │
│      definition: "...",                 │
│      createdAt: Date                    │
│    }                                     │
│  ])                                      │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│  Return to Mobile App                  │
│  {                                       │
│    success: true,                       │
│    data: [{ ... }, { ... }],           │
│    message: "Generated 10 flashcards"  │
│  }                                       │
└──────────────┬──────────────────────────┘
               │
               ▼
        ┌─────────────┐
        │  Mobile App │
        │  Display    │
        │  Flashcard  │
        │  List       │
        └─────────────┘
```

---

## 🔐 Security Architecture

### Authentication Layer

```
┌─────────────────────────────────────────┐
│  Password Hashing (Bcrypt)              │
│  ┌─────────────────────────────────────┐│
│  │ User enters: "password123"          ││
│  │ Hashed: $2b$10$X7k9Z...Aq4O2...   ││
│  │ Stored in DB: Only hash, never pwd  ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│  JWT Token Generation                   │
│  ┌─────────────────────────────────────┐│
│  │ Header: { alg: "HS256", typ: "JWT" }││
│  │ Payload: {                          ││
│  │   userId: "...",                    ││
│  │   email: "...",                     ││
│  │   iat: 1234567890,                  ││
│  │   exp: 1234654290 (7 days)          ││
│  │ }                                    ││
│  │ Signature: HMAC-SHA256(secret)      ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│  Token Storage (Mobile)                  │
│  AsyncStorage: {                         │
│    token: "eyJhbGc...",                 │
│    userId: "..."                         │
│  }                                       │
└─────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│  Request with Token                      │
│  Header: {                               │
│    Authorization: "Bearer eyJhbGc..."   │
│  }                                       │
└─────────────────────────────────────────┘
```

### Authorization Layer

```
┌──────────────────────────────┐
│  Protected Endpoint          │
│  PUT /api/notes/:noteId      │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────────────┐
│  Step 1: Verify JWT Token           │
│  ✓ Signature valid                  │
│  ✓ Not expired                      │
│  ✓ Extract userId                   │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Step 2: Fetch Resource from DB     │
│  const note = await Note.findById(id)│
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Step 3: Ownership Check            │
│  if (note.userId !== req.user.id) {  │
│    return 403 Forbidden              │
│  }                                    │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Step 4: Allow Operation            │
│  ✓ User owns the resource           │
│  ✓ Proceed with update               │
└──────────────────────────────────────┘
```

### Input Validation Layer

```
┌──────────────────────────────┐
│  Incoming Request            │
│  POST /api/auth/register     │
│  {                           │
│    name: "u",               │
│    email: "not-email",      │
│    password: "short"        │
│  }                          │
└──────────────┬───────────────┘
               │
┌──────────────▼────────────────────────┐
│  Validation Rules Check              │
│  ┌──────────────────────────────────┐ │
│  │ name:                            │ │
│  │   ✗ Length < 2 chars             │ │
│  │   ✗ Required                     │ │
│  │                                  │ │
│  │ email:                           │ │
│  │   ✗ Invalid format               │ │
│  │   ✓ Required                     │ │
│  │                                  │ │
│  │ password:                        │ │
│  │   ✗ Too short (< 6 chars)       │ │
│  │   ✗ No uppercase letter          │ │
│  │   ✗ No number                    │ │
│  └──────────────────────────────────┘ │
└──────────────┬────────────────────────┘
               │
┌──────────────▼────────────────────────┐
│  Return Error Response               │
│  {                                   │
│    success: false,                   │
│    message: "Validation failed",    │
│    errors: [                         │
│      "Name must be 2-100 chars",    │
│      "Email format invalid",         │
│      "Password too weak"             │
│    ]                                 │
│  }                                   │
└──────────────────────────────────────┘
```

### Rate Limiting Layer

```
┌──────────────────────────────────────┐
│  Request Tracking                    │
│                                      │
│  [Auth Endpoint: /api/auth/login]   │
│  IP: 192.168.1.100                  │
│  Time Window: 15 minutes            │
│  Requests: 1, 2, 3, 4, 5, 6...     │
│                                      │
│  Limit: 5 per 15 minutes            │
│  Status: ✗ Exceeded on 6th request  │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Return 429 (Too Many Requests)     │
│  {                                   │
│    statusCode: 429,                  │
│    message: "Too many attempts",    │
│    retryAfter: 900 (15 min in sec)  │
│  }                                   │
└──────────────────────────────────────┘
```

---

## 💾 Data Flow

### Note Creation Flow

```
┌─────────────┐
│  User Input │
│  in Mobile  │
└──────┬──────┘
       │
       │ 1. Validate form data (client-side)
       │
┌──────▼──────────────────────────────┐
│  POST /api/notes                    │
│  Header: Authorization: "Bearer..." │
│  Body: {                            │
│    title: "Chemistry Notes",       │
│    subject: "Chemistry",            │
│    content: "..."                   │
│  }                                  │
└──────┬──────────────────────────────┘
       │
       │ 2. Server-side validation
       │
┌──────▼──────────────────────────────┐
│  validationMiddleware              │
│  ✓ title not empty                 │
│  ✓ title 2-100 chars               │
│  ✓ content not empty               │
│  ✓ subject valid                   │
└──────┬──────────────────────────────┘
       │
       │ 3. Authentication check
       │
┌──────▼──────────────────────────────┐
│  authMiddleware                    │
│  ✓ JWT token valid                 │
│  ✓ req.user.id = userId            │
└──────┬──────────────────────────────┘
       │
       │ 4. Create Note object
       │
┌──────▼──────────────────────────────┐
│  Note.create({                      │
│    userId: req.user.id,             │
│    title: "Chemistry Notes",       │
│    subject: "Chemistry",            │
│    content: "...",                  │
│    createdAt: Date.now(),          │
│    updatedAt: Date.now()           │
│  })                                 │
└──────┬──────────────────────────────┘
       │
       │ 5. Save to MongoDB
       │
┌──────▼──────────────────────────────┐
│  MongoDB                           │
│  INSERT INTO notes {...}           │
│  Returns: _id (ObjectId)           │
└──────┬──────────────────────────────┘
       │
       │ 6. Return response
       │
┌──────▼──────────────────────────────┐
│  Response:                          │
│  {                                  │
│    success: true,                   │
│    data: {                          │
│      _id: "60d5ec49f1b2c...",       │
│      title: "Chemistry Notes",     │
│      subject: "Chemistry",          │
│      createdAt: "2024-04-18T..."   │
│    },                               │
│    message: "Note created"         │
│  }                                  │
└──────┬──────────────────────────────┘
       │
┌──────▼──────────────────────────────┐
│  Mobile App                        │
│  1. Parse response                 │
│  2. Add to notes list (local state)│
│  3. Show success message           │
│  4. Navigate to note detail        │
└──────────────────────────────────────┘
```

---

## 📑 Database Schema Overview

```
User
├── _id: ObjectId (Primary Key)
├── name: String
├── email: String (Unique, Indexed)
├── password: String (Hashed)
├── createdAt: Date (Indexed)
└── updatedAt: Date

Note (Indexed: userId + createdAt, userId + subject)
├── _id: ObjectId
├── userId: ObjectId (Foreign Key → User)
├── title: String
├── subject: String
├── content: String
├── pdfUrl: String (Optional)
├── createdAt: Date
└── updatedAt: Date

Flashcard (Indexed: userId + createdAt, noteId)
├── _id: ObjectId
├── userId: ObjectId (Foreign Key)
├── noteId: ObjectId (Foreign Key → Note)
├── term: String
├── definition: String
├── difficulty: String (easy, medium, hard)
├── createdAt: Date
└── updatedAt: Date

Quiz (Indexed: userId + createdAt, noteId)
├── _id: ObjectId
├── userId: ObjectId
├── noteId: ObjectId (Optional)
├── title: String
├── questions: [Object] (Array of question objects)
├── createdAt: Date
└── updatedAt: Date

Performance
├── _id: ObjectId
├── userId: ObjectId
├── quizId: ObjectId (Foreign Key → Quiz)
├── score: Number
├── totalQuestions: Number
├── attemptDate: Date
├── weakAreas: [String]
└── feedback: String

StudyPlan
├── _id: ObjectId
├── userId: ObjectId
├── title: String
├── subject: String
├── startDate: Date
├── endDate: Date
├── sessions: Number
├── status: String (active, completed, paused)
├── createdAt: Date
└── updatedAt: Date

Resource
├── _id: ObjectId
├── userId: ObjectId
├── title: String
├── fileUrl: String
├── fileType: String (pdf, image, etc.)
├── fileSize: Number
├── createdAt: Date
└── updatedAt: Date
```

---

## 🌐 Deployment Architecture

### Production Environment

```
┌────────────────────────────────────────────────┐
│          Internet (Public)                      │
└─────────────────────┬──────────────────────────┘
                      │
                      │ HTTPS
                      ▼
        ┌─────────────────────────┐
        │  Heroku / Railway / AWS │
        │  Load Balancer / Proxy  │
        └────────────┬────────────┘
                     │
                     ▼
        ┌─────────────────────────┐
        │   Node.js App Server    │
        │   (Express Backend)      │
        │   Port: 8000            │
        └────────────┬────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
┌──────────────────┐    ┌──────────────────┐
│ MongoDB Atlas    │    │ Groq API         │
│ Cloud Database   │    │ (HTTPS)          │
│ • Connection Pool│    │ • API Key Auth   │
│ • Backups        │    │ • Rate Limit     │
│ • Monitoring     │    │ • Failover       │
└──────────────────┘    └──────────────────┘

File Storage:
┌──────────────────┐
│ Server Uploads/  │
│ Directory        │
│ (or S3 for       │
│  scalability)    │
└──────────────────┘
```

---

## 📊 Technology Choices & Justification

| Component | Technology | Why Chosen |
|-----------|------------|-----------|
| Frontend | React Native | Cross-platform (iOS/Android) |
| Backend | Node.js + Express | JavaScript full-stack, fast development |
| Database | MongoDB | NoSQL flexibility, good for prototyping |
| Auth | JWT + bcrypt | Stateless, scalable, industry standard |
| File Upload | Multer | Lightweight, middleware-based |
| AI | Groq API | Free tier, fast LLM inference |
| Validation | express-validator | Comprehensive, widely used |
| Security | Helmet.js | Protects against common attacks |
| Rate Limiting | express-rate-limit | Simple, configurable |
| Deployment | Heroku/Railway | Easy setup, managed infrastructure |

---

## ✅ Architecture Compliance

- ✅ **RESTful Design:** Proper HTTP methods and status codes
- ✅ **Separation of Concerns:** Controllers, routes, models, middleware separated
- ✅ **Scalability:** Pagination, indexing, rate limiting
- ✅ **Security:** JWT, validation, authorization checks
- ✅ **Error Handling:** Centralized error middleware
- ✅ **Code Quality:** Consistent naming, async/await patterns
- ✅ **Documentation:** Clear code comments and documentation
- ✅ **Testability:** Modular structure enables testing

---

**Last Updated:** April 18, 2026

