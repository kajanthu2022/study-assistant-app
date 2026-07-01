# Database Schema Documentation

## 📊 Overview

The Study Assistant uses MongoDB with Mongoose ORM for data persistence. This document describes all collections, their schemas, relationships, and indexes.

**Database:** MongoDB Atlas (Cloud)  
**ODM:** Mongoose v9.3.3

---

## 👤 User Collection

**Purpose:** Store user accounts and authentication data

```javascript
UserSchema = {
  _id: ObjectId (Auto-generated),
  name: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 100,
    trim: true
  },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
    index: true  // 🔍 Indexed for fast login lookups
  },
  password: {
    type: String,
    required: true,
    minlength: 6,
    select: false  // Excluded from queries by default
  },
  createdAt: {
    type: Date,
    default: Date.now,
    index: true  // 🔍 For sorting users by join date
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

**Indexes:**
- `email` (Unique, for login queries)
- `createdAt` (For sorting/filtering)

**Key Methods:**
- `pre('save')` - Hash password before saving
- `comparePassword()` - Verify password during login

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b2c..."),
  "name": "John Doe",
  "email": "john@example.com",
  "password": "$2b$10$X7k9Z...Aq4O2...",
  "createdAt": ISODate("2024-04-18T10:30:00Z"),
  "updatedAt": ISODate("2024-04-18T10:30:00Z")
}
```

---

## 📝 Note Collection

**Purpose:** Store user study notes

```javascript
NoteSchema = {
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true  // 🔍 For filtering notes by user
  },
  title: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 200,
    trim: true
  },
  subject: {
    type: String,
    required: true,
    enum: ['Mathematics', 'Science', 'Chemistry', 'Physics', 'Biology', 'Other'],
    trim: true
  },
  content: {
    type: String,
    required: true,
    minlength: 1,
    maxlength: 50000
  },
  pdfUrl: {
    type: String,
    default: null
  },
  tags: {
    type: [String],
    default: []
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

**Indexes:**
- `(userId, createdAt)` - Compound index for user's notes sorted by date
- `(userId, subject)` - Compound index for filtering notes by subject

**Relationships:**
- One User → Many Notes (1:N)
- One Note → Many Flashcards
- One Note → Many Quizzes

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b2d..."),
  "userId": ObjectId("60d5ec49f1b2c..."),
  "title": "Chemistry Basics",
  "subject": "Chemistry",
  "content": "Atomic structure... [long content]",
  "pdfUrl": "/uploads/note_12345.pdf",
  "tags": ["chemistry", "atoms", "elements"],
  "createdAt": ISODate("2024-04-18T10:30:00Z"),
  "updatedAt": ISODate("2024-04-18T11:00:00Z")
}
```

---

## 🎴 Flashcard Collection

**Purpose:** Store flashcards for spaced repetition learning

```javascript
FlashcardSchema = {
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true
  },
  noteId: {
    type: ObjectId,
    ref: 'Note',
    default: null,
    index: true  // 🔍 For finding flashcards by note
  },
  term: {
    type: String,
    required: true,
    minlength: 1,
    maxlength: 200,
    trim: true
  },
  definition: {
    type: String,
    required: true,
    minlength: 1,
    maxlength: 2000,
    trim: true
  },
  difficulty: {
    type: String,
    enum: ['easy', 'medium', 'hard'],
    default: 'medium'
  },
  reviewCount: {
    type: Number,
    default: 0
  },
  lastReviewDate: {
    type: Date,
    default: null
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

**Indexes:**
- `(userId, createdAt)` - For listing user's flashcards
- `noteId` - For finding all flashcards in a note

**Relationships:**
- One User → Many Flashcards (1:N)
- One Note → Many Flashcards (1:N, optional)

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b2e..."),
  "userId": ObjectId("60d5ec49f1b2c..."),
  "noteId": ObjectId("60d5ec49f1b2d..."),
  "term": "Photosynthesis",
  "definition": "Process by which plants convert sunlight into chemical energy...",
  "difficulty": "medium",
  "reviewCount": 5,
  "lastReviewDate": ISODate("2024-04-18T10:00:00Z"),
  "createdAt": ISODate("2024-04-18T10:30:00Z"),
  "updatedAt": ISODate("2024-04-18T11:00:00Z")
}
```

---

## 📋 Quiz Collection

**Purpose:** Store quizzes and questions

```javascript
QuizSchema = {
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true
  },
  noteId: {
    type: ObjectId,
    ref: 'Note',
    default: null,
    index: true  // 🔍 For quizzes generated from note
  },
  title: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 200,
    trim: true
  },
  description: {
    type: String,
    default: ''
  },
  questions: {
    type: [{
      question: {
        type: String,
        required: true
      },
      questionType: {
        type: String,
        enum: ['mcq', 'shortanswer'],
        default: 'mcq'
      },
      options: {
        type: [String],
        // Required for MCQ, empty for short answer
      },
      correctAnswer: {
        type: String,
        required: true
      },
      createdAt: {
        type: Date,
        default: Date.now
      }
    }],
    required: true,
    validate: {
      validator: (arr) => arr.length > 0,
      message: 'Quiz must have at least one question'
    }
  },
  passingScore: {
    type: Number,
    default: 60,
    min: 0,
    max: 100
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

**Indexes:**
- `(userId, createdAt)` - For listing user's quizzes
- `noteId` - For finding quizzes by note

**Relationships:**
- One User → Many Quizzes (1:N)
- One Note → Many Quizzes (1:N, optional)
- One Quiz → Many Performance Records (1:N)

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b2f..."),
  "userId": ObjectId("60d5ec49f1b2c..."),
  "noteId": ObjectId("60d5ec49f1b2d..."),
  "title": "Chemistry Quiz 1",
  "description": "Basic chemistry concepts",
  "questions": [
    {
      "question": "What is the atomic number of oxygen?",
      "questionType": "mcq",
      "options": ["6", "7", "8", "9"],
      "correctAnswer": "8",
      "createdAt": ISODate("2024-04-18T10:30:00Z")
    }
  ],
  "passingScore": 70,
  "createdAt": ISODate("2024-04-18T10:30:00Z"),
  "updatedAt": ISODate("2024-04-18T11:00:00Z")
}
```

---

## 📊 Performance Collection

**Purpose:** Store quiz attempt results and performance metrics

```javascript
PerformanceSchema = {
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true  // 🔍 For user's performance history
  },
  quizId: {
    type: ObjectId,
    ref: 'Quiz',
    required: true,
    index: true  // 🔍 For quiz statistics
  },
  score: {
    type: Number,
    required: true,
    min: 0,
    max: 100
  },
  totalQuestions: {
    type: Number,
    required: true,
    min: 1
  },
  correctAnswers: {
    type: Number,
    default: 0
  },
  percentage: {
    type: Number,
    required: true,
    min: 0,
    max: 100
  },
  timeTaken: {
    type: Number,
    default: 0  // In seconds
  },
  weakAreas: {
    type: [String],
    default: []
  },
  feedback: {
    type: String,
    default: ''
  },
  attemptDate: {
    type: Date,
    default: Date.now,
    index: true  // 🔍 For sorting by attempt date
  }
}
```

**Indexes:**
- `(userId, attemptDate)` - For user's recent attempts
- `quizId` - For quiz statistics

**Relationships:**
- One User → Many Performance Records (1:N)
- One Quiz → Many Performance Records (1:N)

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b30..."),
  "userId": ObjectId("60d5ec49f1b2c..."),
  "quizId": ObjectId("60d5ec49f1b2f..."),
  "score": 8,
  "totalQuestions": 10,
  "correctAnswers": 8,
  "percentage": 80,
  "timeTaken": 300,
  "weakAreas": ["Bonding", "Equilibrium"],
  "feedback": "Good effort, focus on weak areas",
  "attemptDate": ISODate("2024-04-18T10:30:00Z")
}
```

---

## 📅 StudyPlan Collection

**Purpose:** Store study schedules and plans

```javascript
StudyPlanSchema = {
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true  // 🔍 For user's study plans
  },
  title: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 200,
    trim: true
  },
  subject: {
    type: String,
    required: true,
    trim: true
  },
  description: {
    type: String,
    default: ''
  },
  startDate: {
    type: Date,
    required: true
  },
  endDate: {
    type: Date,
    required: true,
    validate: {
      validator: function(val) {
        return val > this.startDate;
      },
      message: 'End date must be after start date'
    }
  },
  duration: {
    type: Number,
    required: true,
    min: 5,
    max: 480,
    description: 'Duration in minutes'
  },
  status: {
    type: String,
    enum: ['active', 'completed', 'paused'],
    default: 'active',
    index: true  // 🔍 For filtering by status
  },
  goals: {
    type: [String],
    default: []
  },
  progress: {
    type: Number,
    default: 0,
    min: 0,
    max: 100
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

**Indexes:**
- `(userId, date)` - For user's plans by date
- `(userId, status)` - For filtering by status

**Relationships:**
- One User → Many StudyPlans (1:N)

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b31..."),
  "userId": ObjectId("60d5ec49f1b2c..."),
  "title": "Chemistry Module",
  "subject": "Chemistry",
  "description": "Complete chemistry module preparation",
  "startDate": ISODate("2024-04-19T00:00:00Z"),
  "endDate": ISODate("2024-05-19T00:00:00Z"),
  "duration": 120,
  "status": "active",
  "goals": ["Learn periodic table", "Understand bonding"],
  "progress": 45,
  "createdAt": ISODate("2024-04-18T10:30:00Z"),
  "updatedAt": ISODate("2024-04-18T11:00:00Z")
}
```

---

## 📦 Resource Collection

**Purpose:** Store uploaded study resources and files

```javascript
ResourceSchema = {
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true  // 🔍 For user's resources
  },
  title: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 200,
    trim: true
  },
  subject: {
    type: String,
    default: 'General',
    trim: true
  },
  fileUrl: {
    type: String,
    required: true
  },
  fileName: {
    type: String,
    required: true
  },
  fileType: {
    type: String,
    required: true,
    enum: ['pdf', 'jpg', 'jpeg', 'png', 'gif'],
    lowercase: true
  },
  fileSize: {
    type: Number,
    required: true,
    max: 10485760,  // 10MB in bytes
    description: 'File size in bytes'
  },
  description: {
    type: String,
    default: ''
  },
  downloadCount: {
    type: Number,
    default: 0
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

**Indexes:**
- `(userId, createdAt)` - For user's resources by date
- `(userId, fileType)` - For filtering by file type

**Relationships:**
- One User → Many Resources (1:N)

**Example Document:**
```json
{
  "_id": ObjectId("60d5ec49f1b32..."),
  "userId": ObjectId("60d5ec49f1b2c..."),
  "title": "Chemistry Textbook",
  "subject": "Chemistry",
  "fileUrl": "/uploads/resource_12345.pdf",
  "fileName": "resource_12345.pdf",
  "fileType": "pdf",
  "fileSize": 5242880,
  "description": "Complete chemistry textbook",
  "downloadCount": 3,
  "createdAt": ISODate("2024-04-18T10:30:00Z"),
  "updatedAt": ISODate("2024-04-18T10:30:00Z")
}
```

---

## 🔗 Entity Relationship Diagram

```
┌─────────────┐
│   User      │
│             │
│ - _id (PK)  │
│ - name      │
│ - email     │
│ - password  │
└──────┬──────┘
       │
       │ 1:N
       ├─────────────────────┬──────────────┬──────────────┐
       │                     │              │              │
       ▼                     ▼              ▼              ▼
   ┌────────┐          ┌──────────┐  ┌──────────┐  ┌─────────────┐
   │ Note   │          │Flashcard │  │  Quiz    │  │ StudyPlan   │
   │        │          │          │  │          │  │             │
   │- noteId│◄─────────│          │  │          │  │- title      │
   │- title │          │- term    │  │- title   │  │- startDate  │
   │- content          │-def      │  │- questions   │- endDate    │
   └────┬───┘          └──┬───────┘  └────┬─────┘  └─────────────┘
        │                 │               │
        │ 1:N             │ (optional)    │ 1:N
        │                 │               │
        ├─────────────────┤               │
        │                 │               │
        ▼                 │               ▼
   ┌──────────┐           │          ┌────────────┐
   │Flashcard │◄──────────┴──────────│Performance │
   │          │                      │            │
   │- noteId  │         (optional)   │- quizId    │
   └──────────┘                      │- score     │
                                     │- weakAreas │
                                     └────────────┘

   ┌──────────────┐
   │  Resource    │
   │              │
   │- fileUrl     │
   │- fileType    │
   │- fileSize    │
   └──────────────┘
```

---

## 🔍 Indexes Summary

| Collection | Index | Type | Purpose |
|-----------|-------|------|---------|
| User | email | Unique | Fast login lookups |
| User | createdAt | Single | Sorting users |
| Note | (userId, createdAt) | Compound | User's notes sorted |
| Note | (userId, subject) | Compound | Filter by subject |
| Flashcard | (userId, createdAt) | Compound | User's flashcards |
| Flashcard | noteId | Single | Find by note |
| Quiz | (userId, createdAt) | Compound | User's quizzes |
| Quiz | noteId | Single | Find by note |
| Performance | (userId, attemptDate) | Compound | User's attempts |
| Performance | quizId | Single | Quiz statistics |
| StudyPlan | (userId, date) | Compound | Plans by date |
| StudyPlan | (userId, status) | Compound | Filter by status |
| Resource | (userId, createdAt) | Compound | User's resources |
| Resource | (userId, fileType) | Compound | Filter by type |

---

## 💾 Data Validation Rules

| Field | Rule | Example |
|-------|------|---------|
| User.name | 2-100 chars | "John Doe" |
| User.email | Valid email | "john@example.com" |
| User.password | Min 6 chars, upper + number | "Password123" |
| Note.title | 2-200 chars | "Chemistry Basics" |
| Note.content | 1-50000 chars | "Atomic structure..." |
| Flashcard.term | 1-200 chars | "Photosynthesis" |
| Flashcard.definition | 1-2000 chars | "Process where plants..." |
| Quiz.title | 2-200 chars | "Chemistry Quiz 1" |
| Performance.score | 0-100 | 85 |
| StudyPlan.duration | 5-480 minutes | 120 |
| Resource.fileSize | Max 10MB | 5242880 |

---

## 🔐 Data Privacy

- User passwords: Hashed with bcrypt (never stored as plain text)
- User data: Filtered by userId in all queries
- Ownership: Always verified before update/delete
- File URLs: Securely stored and accessed
- Sensitive fields: Excluded from select statements (e.g., password)

---

## 📈 Performance Considerations

### Query Optimization
- All user-scoped queries use indexed fields
- Compound indexes for common filter + sort patterns
- Pagination prevents large result sets

### Database Indexing
- Indexes created on all frequently queried fields
- Compound indexes for multi-field filters
- Regular index maintenance and monitoring

### Connection Pooling
- MongoDB Atlas provides managed connection pools
- Mongoose default pool size: 5 connections
- Configurable for high-traffic applications

---

## 🔄 Schema Relationships

### One-to-Many (1:N)
```
User (1) ──→ Many Notes
User (1) ──→ Many Flashcards
User (1) ──→ Many Quizzes
User (1) ──→ Many Performance Records
User (1) ──→ Many StudyPlans
User (1) ──→ Many Resources
```

### Optional References
```
Note (optional) ──→ Flashcard
Note (optional) ──→ Quiz
Quiz (1) ──→ Performance Records
```

---

## 📝 Example Queries

### Find User's Notes (Paginated)
```javascript
Note.find({ userId: userObjectId })
  .sort({ createdAt: -1 })
  .skip((page - 1) * limit)
  .limit(limit)
  // Uses index: (userId, createdAt)
```

### Find Flashcards by Note
```javascript
Flashcard.find({ noteId: noteObjectId })
  .sort({ createdAt: -1 })
  // Uses index: noteId
```

### Get User's Performance Analytics
```javascript
Performance.find({ userId: userObjectId })
  .sort({ attemptDate: -1 })
  .limit(10)
  // Uses index: (userId, attemptDate)
```

---

## ✅ Schema Compliance

- ✅ Normalized design (no data duplication)
- ✅ Proper indexes for query performance
- ✅ Validation at schema level
- ✅ Relationship integrity with references
- ✅ Audit fields (createdAt, updatedAt)
- ✅ Security (password hashing, field exclusion)
- ✅ Scalability (pagination-ready, indexed)

---

**Last Updated:** April 18, 2026  
**Schema Version:** 1.0

