# API Documentation

## 📝 Overview

This document provides complete API endpoint reference for the Study Assistant Backend.

**Base URL:** `http://localhost:8000/api` (Development)  
**Base URL:** `https://your-app-name.herokuapp.com/api` (Production)  
**Authentication:** JWT Bearer Token required for protected endpoints

---

## 🔐 Authentication Endpoints

### Register New User

```
POST /api/auth/register
Content-Type: application/json

Request Body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Password123"
}

Response (201):
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "_id": "60d5ec49f1b2c...",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}

Error (400):
{
  "success": false,
  "message": "Validation failed",
  "errors": ["Password too weak"]
}
```

**Validation Rules:**
- `name`: 2-100 characters, required
- `email`: Valid email format, unique, required
- `password`: Min 6 chars, must contain uppercase + number

---

### Login

```
POST /api/auth/login
Content-Type: application/json

Request Body:
{
  "email": "john@example.com",
  "password": "Password123"
}

Response (200):
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "_id": "60d5ec49f1b2c...",
      "name": "John Doe",
      "email": "john@example.com"
    }
  }
}

Error (401):
{
  "success": false,
  "message": "Invalid credentials"
}
```

**Rate Limit:** 5 attempts per 15 minutes

---

### Logout

```
POST /api/auth/logout
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

## 👤 User Endpoints

### Get Current User Profile

```
GET /api/users/me
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Protected:** ✅ Requires JWT

---

### Update User Profile

```
PUT /api/users/:id
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "name": "Jane Doe"
}

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "name": "Jane Doe",
    "email": "john@example.com",
    "updatedAt": "2024-04-18T11:00:00Z"
  }
}

Error (403):
{
  "success": false,
  "message": "Unauthorized - Cannot modify other users"
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

### Delete User Account

```
DELETE /api/users/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "User account deleted successfully"
}

Error (403):
{
  "success": false,
  "message": "Unauthorized - Cannot delete other users"
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

## 📝 Note Endpoints

### Create Note

```
POST /api/notes
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "title": "Chemistry Basics",
  "subject": "Chemistry",
  "content": "Atomic structure...",
  "tags": ["chemistry", "atoms"]
}

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "userId": "60d5ec49f1b2c...",
    "title": "Chemistry Basics",
    "subject": "Chemistry",
    "content": "Atomic structure...",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Validation Rules:**
- `title`: 2-200 characters, required
- `subject`: Required
- `content`: Required
- `tags`: Optional array

---

### Get All Notes (Paginated)

```
GET /api/notes?page=1&limit=20
Authorization: Bearer <token>

Query Parameters:
- page: Page number (default: 1)
- limit: Items per page (default: 20, max: 100)
- sort: Sort by (createdAt, updatedAt, title)
- order: asc or desc

Response (200):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "title": "Chemistry Basics",
      "subject": "Chemistry",
      "content": "...",
      "createdAt": "2024-04-18T10:30:00Z"
    }
  ],
  "pagination": {
    "total": 50,
    "pages": 3,
    "currentPage": 1,
    "pageSize": 20
  }
}
```

**Protected:** ✅ Requires JWT

---

### Get Single Note

```
GET /api/notes/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "userId": "60d5ec49f1b2c...",
    "title": "Chemistry Basics",
    "subject": "Chemistry",
    "content": "Atomic structure...",
    "pdfUrl": "/uploads/note_12345.pdf",
    "createdAt": "2024-04-18T10:30:00Z",
    "updatedAt": "2024-04-18T11:00:00Z"
  }
}

Error (404):
{
  "success": false,
  "message": "Note not found"
}
```

**Protected:** ✅ Requires JWT

---

### Update Note

```
PUT /api/notes/:id
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "title": "Chemistry Basics - Updated",
  "content": "New content..."
}

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "title": "Chemistry Basics - Updated",
    "content": "New content...",
    "updatedAt": "2024-04-18T12:00:00Z"
  }
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

### Delete Note

```
DELETE /api/notes/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "Note deleted successfully"
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

### Upload PDF to Note

```
POST /api/notes/upload-pdf
Authorization: Bearer <token>
Content-Type: multipart/form-data

Form Data:
- noteId: ObjectId (required)
- pdf: File (required, max 5MB, PDF only)

Response (200):
{
  "success": true,
  "data": {
    "noteId": "60d5ec49f1b2c...",
    "pdfUrl": "/uploads/note_12345.pdf",
    "fileName": "note_12345.pdf"
  }
}

Error (413):
{
  "success": false,
  "message": "File size exceeds 5MB limit"
}
```

**Protected:** ✅ Requires JWT

**File Constraints:**
- Format: PDF only
- Max size: 5MB
- Stored on server

---

## 🎴 Flashcard Endpoints

### Create Flashcard

```
POST /api/flashcards
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "noteId": "60d5ec49f1b2c...",
  "term": "Photosynthesis",
  "definition": "Process where plants convert light into chemical energy...",
  "difficulty": "medium"
}

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "userId": "60d5ec49f1b2c...",
    "noteId": "60d5ec49f1b2c...",
    "term": "Photosynthesis",
    "definition": "Process where plants...",
    "difficulty": "medium",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Validation Rules:**
- `term`: 1-200 characters, required
- `definition`: 1-1000 characters, required
- `noteId`: Valid ObjectId (optional)
- `difficulty`: easy, medium, hard (optional)

---

### Get All Flashcards (Paginated)

```
GET /api/flashcards?page=1&limit=20&noteId=...
Authorization: Bearer <token>

Query Parameters:
- page: Page number (default: 1)
- limit: Items per page (default: 20)
- noteId: Filter by note (optional)
- difficulty: Filter by difficulty (optional)

Response (200):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "term": "Photosynthesis",
      "definition": "...",
      "difficulty": "medium",
      "createdAt": "2024-04-18T10:30:00Z"
    }
  ],
  "pagination": {
    "total": 45,
    "pages": 3,
    "currentPage": 1,
    "pageSize": 20
  }
}
```

**Protected:** ✅ Requires JWT

---

### Get Single Flashcard

```
GET /api/flashcards/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "term": "Photosynthesis",
    "definition": "...",
    "difficulty": "medium",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Protected:** ✅ Requires JWT

---

### Update Flashcard

```
PUT /api/flashcards/:id
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "definition": "Updated definition...",
  "difficulty": "hard"
}

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "term": "Photosynthesis",
    "definition": "Updated definition...",
    "difficulty": "hard",
    "updatedAt": "2024-04-18T11:00:00Z"
  }
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

### Delete Flashcard

```
DELETE /api/flashcards/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "Flashcard deleted successfully"
}
```

**Protected:** ✅ Requires JWT

---

### Generate Flashcards from Note (AI-Powered)

```
POST /api/flashcards/generate/:noteId
Authorization: Bearer <token>
Content-Type: application/json

Query Parameters:
- count: Number of flashcards to generate (default: 10, max: 20)

Request Body:
{
  "difficulty": "medium"
}

Response (201):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "noteId": "60d5ec49f1b2c...",
      "term": "Photosynthesis",
      "definition": "...",
      "difficulty": "medium",
      "createdAt": "2024-04-18T10:30:00Z"
    },
    { ... more cards ... }
  ],
  "message": "Generated 10 flashcards successfully"
}

Error (422):
{
  "success": false,
  "message": "Failed to parse AI response"
}
```

**Protected:** ✅ Requires JWT  
**Rate Limit:** 10 requests per minute (AI endpoint)  
**Processing Time:** 10-30 seconds (calls Groq API)

---

## 📋 Quiz Endpoints

### Create Quiz

```
POST /api/quizzes
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "noteId": "60d5ec49f1b2c...",
  "title": "Chemistry Quiz 1",
  "description": "Basic chemistry concepts",
  "questions": [
    {
      "question": "What is the atomic number of oxygen?",
      "questionType": "mcq",
      "options": ["6", "7", "8", "9"],
      "correctAnswer": "8"
    }
  ]
}

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "userId": "60d5ec49f1b2c...",
    "noteId": "60d5ec49f1b2c...",
    "title": "Chemistry Quiz 1",
    "questionCount": 1,
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Validation Rules:**
- `title`: 2-200 characters, required
- `questions`: Array of questions, required
- Each question: text, type (mcq/shortanswer), options/answer

---

### Get All Quizzes (Paginated)

```
GET /api/quizzes?page=1&limit=20
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "title": "Chemistry Quiz 1",
      "description": "...",
      "questionCount": 5,
      "createdAt": "2024-04-18T10:30:00Z"
    }
  ],
  "pagination": {
    "total": 25,
    "pages": 2,
    "currentPage": 1,
    "pageSize": 20
  }
}
```

**Protected:** ✅ Requires JWT

---

### Get Single Quiz

```
GET /api/quizzes/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "title": "Chemistry Quiz 1",
    "description": "...",
    "questions": [
      {
        "question": "What is the atomic number of oxygen?",
        "questionType": "mcq",
        "options": ["6", "7", "8", "9"]
      }
    ],
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Protected:** ✅ Requires JWT  
**Note:** Correct answers hidden in GET response

---

### Update Quiz

```
PUT /api/quizzes/:id
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "title": "Chemistry Quiz 1 - Updated",
  "questions": [{ ... }]
}

Response (200):
{
  "success": true,
  "data": { ... updated quiz ... }
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

### Delete Quiz

```
DELETE /api/quizzes/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "Quiz deleted successfully"
}
```

**Protected:** ✅ Requires JWT

---

### Generate Quiz from Note (AI-Powered)

```
POST /api/quizzes/generate/:noteId
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "questionCount": 10
}

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "title": "Auto-generated Quiz",
    "questions": [
      {
        "question": "...",
        "questionType": "mcq",
        "options": ["...", "...", "...", "..."],
        "correctAnswer": "..."
      }
    ]
  }
}

Error (422):
{
  "success": false,
  "message": "Failed to generate quiz from AI"
}
```

**Protected:** ✅ Requires JWT  
**Rate Limit:** 10 requests per minute

---

### Validate Quiz Answers (AI-Powered Grading)

```
POST /api/quizzes/validate/:quizId
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "answers": [
    {
      "questionIndex": 0,
      "answer": "8"
    }
  ]
}

Response (200):
{
  "success": true,
  "data": {
    "score": 8,
    "totalQuestions": 10,
    "percentage": 80,
    "feedback": {
      "0": "Correct! Oxygen has 8 protons",
      "1": "Incorrect. The correct answer is..."
    },
    "weakAreas": ["Periodic table", "Atomic structure"]
  }
}
```

**Protected:** ✅ Requires JWT  
**Rate Limit:** 10 requests per minute  
**Note:** Uses AI to evaluate answers and provide feedback

---

## 📊 Performance Endpoints

### Record Quiz Result

```
POST /api/performance
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "quizId": "60d5ec49f1b2c...",
  "score": 8,
  "totalQuestions": 10,
  "weakAreas": ["Periodic table", "Bonding"],
  "feedback": "Good effort, focus on weak areas"
}

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "userId": "60d5ec49f1b2c...",
    "quizId": "60d5ec49f1b2c...",
    "score": 8,
    "totalQuestions": 10,
    "percentage": 80,
    "attemptDate": "2024-04-18T10:30:00Z"
  }
}
```

**Validation Rules:**
- `quizId`: Valid ObjectId, required
- `score`: 0-100, required
- `totalQuestions`: Positive integer, required

---

### Get Performance History (Paginated)

```
GET /api/performance?page=1&limit=20
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "quizId": "60d5ec49f1b2c...",
      "score": 8,
      "totalQuestions": 10,
      "percentage": 80,
      "attemptDate": "2024-04-18T10:30:00Z"
    }
  ],
  "pagination": {
    "total": 30,
    "pages": 2,
    "currentPage": 1,
    "pageSize": 20
  }
}
```

**Protected:** ✅ Requires JWT

---

### Get Analytics & Insights

```
GET /api/performance/analytics
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": {
    "averageScore": 78.5,
    "totalAttempts": 15,
    "bestScore": 95,
    "worstScore": 60,
    "weakAreas": ["Bonding", "Equilibrium"],
    "strongAreas": ["Atomic structure", "Reactions"],
    "recentProgress": [
      { date: "2024-04-18", score: 85 },
      { date: "2024-04-17", score: 80 }
    ]
  }
}
```

**Protected:** ✅ Requires JWT

---

## 📅 Study Plan Endpoints

### Create Study Plan

```
POST /api/studyplans
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "title": "Chemistry Module",
  "subject": "Chemistry",
  "startDate": "2024-04-19T00:00:00Z",
  "endDate": "2024-05-19T00:00:00Z",
  "duration": 30,
  "status": "active"
}

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "title": "Chemistry Module",
    "startDate": "2024-04-19T00:00:00Z",
    "endDate": "2024-05-19T00:00:00Z",
    "status": "active",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

**Validation Rules:**
- `title`: 2-200 characters, required
- `startDate`: ISO8601 date, required
- `endDate`: ISO8601 date (must be after startDate)
- `duration`: 5-480 minutes

---

### Get All Study Plans (Paginated)

```
GET /api/studyplans?page=1&limit=20&status=active
Authorization: Bearer <token>

Query Parameters:
- page: Page number
- limit: Items per page
- status: active, completed, paused (optional)

Response (200):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "title": "Chemistry Module",
      "subject": "Chemistry",
      "startDate": "2024-04-19T00:00:00Z",
      "endDate": "2024-05-19T00:00:00Z",
      "status": "active",
      "createdAt": "2024-04-18T10:30:00Z"
    }
  ],
  "pagination": { ... }
}
```

**Protected:** ✅ Requires JWT

---

### Update Study Plan

```
PUT /api/studyplans/:id
Authorization: Bearer <token>
Content-Type: application/json

Request Body:
{
  "status": "completed"
}

Response (200):
{
  "success": true,
  "data": { ... updated plan ... }
}
```

**Protected:** ✅ Requires JWT + Ownership verification

---

### Delete Study Plan

```
DELETE /api/studyplans/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "Study plan deleted successfully"
}
```

**Protected:** ✅ Requires JWT

---

## 📦 Resource Endpoints

### Upload Resource

```
POST /api/resources
Authorization: Bearer <token>
Content-Type: multipart/form-data

Form Data:
- title: String (required)
- subject: String (optional)
- file: File (required, max 10MB)

Response (201):
{
  "success": true,
  "data": {
    "_id": "60d5ec49f1b2c...",
    "title": "Chemistry Textbook",
    "fileUrl": "/uploads/resource_12345.pdf",
    "fileType": "pdf",
    "fileSize": 5242880,
    "createdAt": "2024-04-18T10:30:00Z"
  }
}

Error (413):
{
  "success": false,
  "message": "File size exceeds 10MB limit"
}
```

**Protected:** ✅ Requires JWT

**File Constraints:**
- Max size: 10MB
- Allowed types: PDF, JPG, PNG, GIF, JPEG

---

### Get All Resources (Paginated)

```
GET /api/resources?page=1&limit=20
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "data": [
    {
      "_id": "60d5ec49f1b2c...",
      "title": "Chemistry Textbook",
      "fileType": "pdf",
      "fileSize": 5242880,
      "createdAt": "2024-04-18T10:30:00Z"
    }
  ],
  "pagination": { ... }
}
```

**Protected:** ✅ Requires JWT

---

### Delete Resource

```
DELETE /api/resources/:id
Authorization: Bearer <token>

Response (200):
{
  "success": true,
  "message": "Resource deleted successfully"
}
```

**Protected:** ✅ Requires JWT

---

## 🔄 Standard Response Format

All responses follow this format:

### Success Response
```json
{
  "success": true,
  "data": { /* response data */ },
  "message": "Operation successful"
}
```

### Paginated Response
```json
{
  "success": true,
  "data": [ /* array of items */ ],
  "pagination": {
    "total": 100,
    "pages": 5,
    "currentPage": 1,
    "pageSize": 20
  },
  "message": "Fetched successfully"
}
```

### Error Response
```json
{
  "success": false,
  "message": "Error message",
  "error": { /* error details */ }
}
```

---

## 🔐 HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Request succeeded |
| 201 | Created - Resource created |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - No/invalid token |
| 403 | Forbidden - Ownership violation |
| 404 | Not Found - Resource not found |
| 413 | Payload Too Large - File too big |
| 422 | Unprocessable - AI parsing error |
| 429 | Too Many Requests - Rate limit |
| 500 | Internal Server Error |

---

## 🔑 Authentication

All protected endpoints require JWT token in header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Token obtained from login endpoint, expires in 7 days.

---

## ⏱️ Rate Limits

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| Authentication | 5 | 15 minutes |
| AI Operations | 10 | 1 minute |
| General | 100 | 15 minutes |

Response on rate limit (429):
```json
{
  "success": false,
  "message": "Too many requests, please try again later"
}
```

---

## 🧪 Testing with Postman

1. **Import Collection:** Use environment variables for base URL
2. **Authentication:** Set `token` variable from login response
3. **Add to Headers:** `Authorization: Bearer {{token}}`
4. **Test Protected Endpoints:** Token auto-added to all requests

---

## 📞 Common Issues

### "Unauthorized" (401)
- Token missing from header
- Token expired (valid 7 days)
- Token malformed

### "Forbidden" (403)
- Trying to modify other user's data
- Check if resource belongs to current user

### "Validation Failed" (400)
- Check error message for specific field
- Ensure all required fields present
- Verify field formats

### "Rate Limited" (429)
- Too many requests in short time
- Wait before retrying
- Check rate limit headers

---

**Last Updated:** April 18, 2026  
**API Version:** 1.0

