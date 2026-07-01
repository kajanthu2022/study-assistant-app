# Study Assistant - AI-Powered Learning Management System

## 📋 Project Overview

**Study Assistant** is a full-stack mobile application that helps students manage their learning efficiently using AI-powered tools. Students can create notes, generate flashcards, take quizzes, track performance, and plan their study schedule—all in one intelligent application.

**Course:** SE2020 – Web and Mobile Technologies  
**Group Assignment (20%)**  
**Semester:** Year 2, Semester 2 (2026)

---

## ✨ Key Features

### 1. **User Authentication**
- ✅ User registration with password hashing
- ✅ Secure login with JWT-based authentication
- ✅ Protected routes (only authenticated users can access)
- ✅ Password validation (minimum 6 characters, uppercase, numbers)

### 2. **Note Management**
- ✅ Create, read, update, delete notes
- ✅ PDF upload and text extraction
- ✅ Organize notes by subject
- ✅ Rich text content support
- ✅ Timestamp tracking (created, updated dates)

### 3. **Flashcard Management**
- ✅ Manual flashcard creation
- ✅ **AI-Powered Generation:** Automatically generate flashcards from notes
- ✅ Study mode with spaced repetition
- ✅ Track learning progress
- ✅ Link flashcards to original notes

### 4. **Quiz System**
- ✅ Create custom quizzes
- ✅ **AI-Powered Quiz Generation:** Generate quizzes from notes
- ✅ **AI-Powered Grading:** Automatic answer evaluation using Groq API
- ✅ Multiple question types (MCQ, short answer)
- ✅ Performance analytics

### 5. **Performance Tracking**
- ✅ Track quiz scores and results
- ✅ Identify weak areas
- ✅ Performance analytics & insights
- ✅ Historical performance tracking

### 6. **Study Planning**
- ✅ Create study schedules
- ✅ Set study goals
- ✅ Track progress
- ✅ Get personalized recommendations

### 7. **Resource Management**
- ✅ Upload and manage study resources
- ✅ File type validation
- ✅ Size-limited uploads (10MB max)
- ✅ Organize by subject/topic

---

## 🛠 Tech Stack

### **Frontend**
- **Framework:** React Native (Expo v54)
- **Navigation:** React Navigation (Stack, Tab, Drawer)
- **State Management:** React Context API + Hooks
- **HTTP Client:** Axios with interceptors
- **Storage:** AsyncStorage for JWT tokens

### **Backend**
- **Runtime:** Node.js
- **Framework:** Express.js v5.2.1
- **Database:** MongoDB (Atlas) with Mongoose v9.3.3
- **Authentication:** JWT (JSON Web Tokens) with bcrypt for password hashing
- **File Upload:** Multer v2.1.1
- **AI Integration:** Groq API (LLaMA 3.3-70B model)
- **Security:** 
  - Helmet.js (HTTP security headers)
  - express-validator (input validation)
  - express-rate-limit (rate limiting)
- **Development:** Nodemon for hot reload

### **Database**
- **MongoDB Atlas:** Cloud-hosted MongoDB
- **Mongoose:** ODM with schema validation
- **Indexes:** Optimized queries with compound indexes

### **Deployment**
- **Backend:** AWS/Heroku/Railway/DigitalOcean (specify your choice)
- **Mobile:** Expo (iOS/Android builds)

---

## 📁 Project Structure

```
study-assistant-app/
├── backend/
│   ├── config/
│   │   ├── db.js                 # MongoDB connection
│   │   └── groqClient.js         # Groq API client
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic
│   │   ├── userController.js     # User management
│   │   ├── noteController.js     # Note CRUD
│   │   ├── flashcardController.js # Flashcard CRUD & AI
│   │   ├── quizController.js     # Quiz CRUD & AI grading
│   │   ├── performanceController.js # Performance tracking
│   │   ├── studyPlanController.js # Study plan CRUD
│   │   └── resourceController.js # Resource management
│   ├── middleware/
│   │   ├── authMiddleware.js     # JWT verification
│   │   ├── errorMiddleware.js    # Error handling
│   │   └── validationMiddleware.js # Input validation
│   ├── models/
│   │   ├── User.js
│   │   ├── Note.js
│   │   ├── Flashcard.js
│   │   ├── Quiz.js
│   │   ├── Performance.js
│   │   ├── StudyPlan.js
│   │   └── Resource.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   ├── noteRoutes.js
│   │   ├── flashcardRoutes.js
│   │   ├── quizRoutes.js
│   │   ├── performanceRoutes.js
│   │   ├── studyPlanRoutes.js
│   │   └── resourceRoutes.js
│   ├── utils/
│   │   └── response.js           # Response formatting
│   ├── uploads/                  # File storage
│   ├── server.js                 # Main app file
│   ├── package.json
│   └── .env.example
│
├── mobile/
│   ├── src/
│   │   ├── navigation/
│   │   │   └── AppNavigator.js   # Navigation setup
│   │   ├── screens/
│   │   │   ├── DashboardScreen.js
│   │   │   ├── auth/
│   │   │   │   ├── LoginScreen.js
│   │   │   │   └── RegisterScreen.js
│   │   │   ├── notes/
│   │   │   │   ├── NotesScreen.js
│   │   │   │   ├── AddNoteScreen.js
│   │   │   │   ├── EditNoteScreen.js
│   │   │   │   └── NoteDetailScreen.js
│   │   │   ├── flashcards/
│   │   │   │   ├── FlashcardScreen.js
│   │   │   │   ├── AddFlashcardScreen.js
│   │   │   │   └── StudyFlashcardScreen.js
│   │   │   ├── quiz/
│   │   │   │   ├── QuizListScreen.js
│   │   │   │   └── QuizAttemptScreen.js
│   │   │   ├── performance/
│   │   │   │   └── PerformanceScreen.js
│   │   │   ├── studyplan/
│   │   │   │   ├── StudyPlanScreen.js
│   │   │   │   └── AddPlanScreen.js
│   │   │   ├── resources/
│   │   │   │   └── ResourcesScreen.js
│   │   │   └── hooks/
│   │   │       └── useApi.js     # Custom hook for API calls
│   │   └── utils/
│   │       ├── api.js            # Axios configuration
│   │       └── response.js
│   ├── App.js
│   ├── app.json
│   ├── index.js
│   └── package.json
│
├── PRODUCTION_READINESS.md
├── IMPLEMENTATION_COMPLETE.md
├── SYSTEM_ARCHITECTURE.md
├── API_DOCUMENTATION.md
├── DATABASE_SCHEMA.md
├── TEAM_RESPONSIBILITY.md
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MongoDB Atlas account (free tier available)
- Groq API key (free tier available)
- Expo CLI

### Backend Setup

```bash
# 1. Navigate to backend
cd backend

# 2. Install dependencies
npm install

# 3. Create .env file
cp .env.example .env

# 4. Edit .env with your credentials
# Required environment variables:
#   - PORT=8000
#   - NODE_ENV=development
#   - MONGO_URI=mongodb+srv://user:password@cluster.mongodb.net/studyapp
#   - JWT_SECRET=your_secret_key_min_32_chars
#   - GROQ_API_KEY=your_groq_api_key
#   - ALLOWED_ORIGINS=http://localhost:19000,http://localhost:3000

# 5. Start development server
npm run dev

# Server runs on http://localhost:8000
```

### Mobile Setup

```bash
# 1. Navigate to mobile
cd mobile

# 2. Install dependencies
npm install

# 3. Start Expo dev server
npx expo start

# 4. Choose platform:
#   - Press 'i' for iOS simulator
#   - Press 'a' for Android emulator
#   - Scan QR code with Expo Go app for physical device

# Note: Update API URL in src/utils/api.js for your backend
```

---

## 🔒 Security Features

### Authentication & Authorization
- ✅ Password hashing using bcrypt
- ✅ JWT-based authentication with 7-day expiration
- ✅ Protected routes with ownership verification
- ✅ Users can only access their own data

### Input Validation
- ✅ Email format validation
- ✅ Password strength requirements
- ✅ ObjectId format validation
- ✅ Array structure validation
- ✅ File type and size validation

### API Security
- ✅ Rate limiting (100 req/15min general, 5 auth/15min, 10 AI/min)
- ✅ CORS whitelist (prevent unauthorized origins)
- ✅ Helmet.js for HTTP security headers
- ✅ Request size limits (10MB)
- ✅ NoSQL injection prevention

### File Upload Security
- ✅ File type validation (PDFs only for notes, PDFs+images for resources)
- ✅ File size limits (5MB PDFs, 10MB resources)
- ✅ Unique filename generation

### Data Safety
- ✅ Safe JSON parsing with error handling
- ✅ Validated AI responses before use
- ✅ No sensitive data in responses
- ✅ Proper error messages (no stack traces to client)

---

## 📊 Database Schema

See [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) for detailed schema documentation.

**Key Entities:**
- **User** - User accounts with authentication
- **Note** - Study notes with PDF support
- **Flashcard** - Flashcards for spaced repetition
- **Quiz** - Quiz questions and answers
- **Performance** - Quiz results and analytics
- **StudyPlan** - Study schedules and goals
- **Resource** - Study materials and files

**Relationships:**
- One User → Many Notes, Flashcards, Quizzes, etc.
- One Note → Many Flashcards, Quizzes
- One Quiz → Many Performance Records

---

## 🔌 API Endpoints

See [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) for complete API reference.

**Summary:**
- **Authentication:** Register, Login, Logout
- **Users:** Get profile, Update, Delete
- **Notes:** CRUD + PDF upload
- **Flashcards:** CRUD + AI generation
- **Quizzes:** CRUD + AI generation + AI grading
- **Performance:** Record results, View analytics
- **Study Plans:** CRUD
- **Resources:** CRUD + File upload

All endpoints (except auth) require JWT authentication.

---

## 🎯 System Architecture

See [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) for detailed diagrams.

```
┌─────────────────────┐
│   Mobile App        │
│  (React Native)     │
└──────────┬──────────┘
           │ REST API
           │ (Axios)
┌──────────▼──────────┐
│   Backend Server    │
│  (Node + Express)   │
├─────────────────────┤
│ ✓ Authentication    │
│ ✓ CRUD Operations   │
│ ✓ AI Integration    │
│ ✓ Rate Limiting     │
│ ✓ File Upload       │
└──────────┬──────────┘
           │ Mongoose
┌──────────▼──────────┐
│   MongoDB Atlas     │
│   (Cloud Database)  │
└─────────────────────┘
           │
┌──────────▼──────────┐
│   Groq API          │
│ (LLaMA 3.3 Model)   │
└─────────────────────┘
```

---

## 👥 Team Responsibility Breakdown

See [TEAM_RESPONSIBILITY.md](./TEAM_RESPONSIBILITY.md) for detailed member roles.

| Member | Module | Responsibility |
|--------|--------|-----------------|
| Member 1 | Authentication | Register, Login, JWT, Password hashing |
| Member 2 | Notes | CRUD, PDF upload, Text extraction |
| Member 3 | Flashcards | CRUD, AI generation, Study interface |
| Member 4 | Quizzes | CRUD, AI generation, Auto-grading |
| Member 5 | Performance | Analytics, Tracking, Insights |
| Member 6 | Deployment & Integration | Backend hosting, Environment config, System integration |

---

## ✅ Quality Assurance

### Code Quality
- ✅ Consistent naming conventions
- ✅ Proper error handling
- ✅ Input validation on all endpoints
- ✅ Async/await patterns
- ✅ DRY principles

### Testing Recommendations
- [ ] Functional testing: Test all CRUD operations
- [ ] Security testing: Test authorization checks
- [ ] Integration testing: Test module interactions
- [ ] Performance testing: Test with pagination
- [ ] Load testing: Test rate limiting

### Deployment Checklist
- [ ] Backend deployed to hosting platform
- [ ] Environment variables configured
- [ ] MongoDB whitelist IP updated
- [ ] HTTPS enabled
- [ ] API endpoints tested in production
- [ ] Mobile app pointing to live API

---

## 📚 Additional Documentation

- [PRODUCTION_READINESS.md](./PRODUCTION_READINESS.md) - Production deployment guide
- [IMPLEMENTATION_COMPLETE.md](./IMPLEMENTATION_COMPLETE.md) - Implementation summary
- [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) - Detailed architecture
- [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) - API reference
- [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) - Database schema details
- [TEAM_RESPONSIBILITY.md](./TEAM_RESPONSIBILITY.md) - Team roles and responsibilities

---

## 🚀 Deployment

### Quick Deploy to Heroku

```bash
# 1. Create Procfile
echo "web: npm start" > backend/Procfile

# 2. Login to Heroku
heroku login

# 3. Create app
heroku create your-app-name

# 4. Set environment variables
heroku config:set MONGO_URI=your_uri
heroku config:set JWT_SECRET=your_secret
heroku config:set GROQ_API_KEY=your_key

# 5. Deploy
git push heroku main

# 6. View logs
heroku logs --tail
```

### Update Mobile API URL

Edit `mobile/src/utils/api.js`:
```javascript
const getAPIURL = () => {
  if (__DEV__) {
    return "http://10.0.2.2:8000/api"; // Android
  }
  return "https://your-app-name.herokuapp.com/api"; // Production
};
```

---

## 🆘 Troubleshooting

### MongoDB Connection Error
```
Solution: Ensure IP address is whitelisted in MongoDB Atlas
Go to Security → Network Access → Add IP address
```

### CORS Error
```
Solution: Update ALLOWED_ORIGINS in .env
ALLOWED_ORIGINS=http://localhost:19000,http://localhost:3000,https://yourfrontend.com
```

### Rate Limit (429 Error)
```
Solution: This is intentional protection. Wait before retrying.
Auth attempts: 5 per 15 minutes
AI requests: 10 per 1 minute
General: 100 per 15 minutes
```

### Validation Error
```
Solution: Check error message for specific field validation rules
- Password: min 6 chars, must have uppercase and number
- Email: must be valid email format
- Required fields: must not be empty
```

---

## 📋 Assignment Completion Checklist

- [x] React Native frontend
- [x] Node.js + Express backend
- [x] MongoDB database
- [x] User authentication (register, login, JWT)
- [x] Protected routes
- [x] CRUD operations for multiple entities
- [x] File upload (PDF + images)
- [x] RESTful API design
- [x] Proper folder structure
- [x] Middleware usage
- [x] Error handling
- [x] Input validation
- [x] No hardcoded data
- [x] Professional documentation
- [ ] **Deployed backend** (Do this before submission!)
- [ ] Live demo with deployed version

---

## 📞 Support & Questions

For assignment-related questions:
1. Check the assignment requirements document
2. Review the API documentation
3. Check the system architecture diagrams
4. Refer to team responsibility breakdown
5. Review production readiness guide

---

## 📝 License

This is an academic project for SLIIT University, Faculty of Computing, SE2020 - Web and Mobile Technologies.

---

**Project Status:** ✅ **Production Ready**  
**Last Updated:** April 18, 2026  
**Version:** 1.0

