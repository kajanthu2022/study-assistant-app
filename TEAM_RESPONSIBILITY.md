# Team Responsibility Breakdown

## 📌 Group Information

**Project Name:** Study Assistant - AI-Powered Learning Management System  
**Course:** SE2020 – Web and Mobile Technologies  
**Assignment:** Full Stack Mobile Application  
**Group Size:** 6 Members  
**Submission Date:** [To be determined]

---

## 🎯 Project Structure

This project is divided into **6 distinct modules**, with each team member responsible for **one complete module**. Each module includes:
- Backend API (Routes, Controllers, Models)
- Mobile Frontend (Screens, Navigation, Integration)
- Database Schema
- Input Validation
- File Upload (if applicable)
- Testing

---

## 👥 Team Member Responsibilities

### **Member 1: Authentication Module Lead**

**Primary Responsibility:** User authentication system foundation

#### Backend Tasks
- **Routes:** `/api/auth/register`, `/api/auth/login`, `/api/auth/logout`
- **Controller:** `authController.js`
  - User registration with validation
  - Login with JWT generation
  - Logout handling
  - Password hashing with bcrypt
- **Model:** `User.js`
  - User schema with email uniqueness
  - Password hashing middleware
  - Indexes on email field

#### Mobile Tasks
- **Screens:**
  - `LoginScreen.js` - Login form with email/password
  - `RegisterScreen.js` - Registration form with validation
- **Navigation:** Setup auth flow in `AppNavigator.js`
- **API Integration:** Handle login/register API calls
- **Token Management:** Store/retrieve JWT in AsyncStorage
- **Error Handling:** Display auth-specific errors

#### Validation
- Email format validation
- Password strength requirements (min 6 chars, uppercase, number)
- Required field validation
- Duplicate email prevention

#### Viva Questions Focus
- Explain password hashing (bcrypt)
- Explain JWT token structure and expiration
- How is token stored in mobile?
- How is token sent with requests?
- Explain auth flow (register → login → token storage)

#### Deliverables
- ✅ Complete auth API endpoints (tested)
- ✅ Auth UI screens (functional)
- ✅ JWT implementation
- ✅ AsyncStorage token management
- ✅ Error handling for auth failures

---

### **Member 2: Notes Module Lead**

**Primary Responsibility:** Note management system with PDF support

#### Backend Tasks
- **Routes:** `/api/notes/*` (CRUD + PDF upload)
- **Controller:** `noteController.js`
  - Create note (POST)
  - Read notes (GET all, paginated)
  - Read single note (GET by id)
  - Update note (PUT)
  - Delete note (DELETE)
  - PDF upload endpoint
- **Model:** `Note.js`
  - Title, subject, content fields
  - PDF URL storage
  - User ownership (userId foreign key)
  - Timestamps (createdAt, updatedAt)
- **Multer Setup:** PDF upload configuration
  - 5MB file size limit
  - PDF type validation
  - Secure filename generation

#### Mobile Tasks
- **Screens:**
  - `NotesScreen.js` - List all notes (paginated)
  - `AddNoteScreen.js` - Create new note form
  - `EditNoteScreen.js` - Edit note form
  - `NoteDetailScreen.js` - View single note
- **Features:**
  - Form validation (title required, min length)
  - PDF file picker and upload
  - Pagination display
  - Loading states during API calls
  - Error messages

#### Database
- Compound indexes: `(userId, createdAt)`
- Compound indexes: `(userId, subject)`
- Enables fast filtering and sorting

#### Validation Rules
- `title`: 2-200 characters
- `subject`: Required, predefined list
- `content`: Required, max 50000 chars
- `pdfUrl`: Optional string

#### Viva Questions Focus
- Explain note creation flow
- How does pagination work?
- How are notes filtered by userId?
- Explain PDF upload process
- How is file size validated?
- What happens if PDF is corrupted?

#### Deliverables
- ✅ Complete CRUD API for notes
- ✅ PDF upload functionality
- ✅ Note list with pagination UI
- ✅ Add/edit/view note screens
- ✅ Database indexes for performance

---

### **Member 3: Flashcard Module Lead**

**Primary Responsibility:** Flashcard management with AI generation

#### Backend Tasks
- **Routes:** `/api/flashcards/*`
- **Controller:** `flashcardController.js`
  - Create flashcard (POST)
  - Read flashcards (GET all, paginated)
  - Read single flashcard (GET by id)
  - Update flashcard (PUT)
  - Delete flashcard (DELETE)
  - **AI Generate:** POST `/api/flashcards/generate/:noteId`
- **Model:** `Flashcard.js`
  - Term and definition fields
  - Link to note (optional)
  - Difficulty level
  - Review tracking
- **AI Integration:** Groq API for generation
  - Safe JSON parsing with error handling
  - Validate response structure
  - Fallback error messages

#### Mobile Tasks
- **Screens:**
  - `FlashcardScreen.js` - List flashcards
  - `AddFlashcardScreen.js` - Create flashcard form
  - `StudyFlashcardScreen.js` - Study mode (flip card)
- **Features:**
  - Flip animation for card reveal
  - Difficulty selector
  - Generate from note button
  - Study progress tracking
  - Loading during AI generation

#### AI Features
- Generate flashcards from note content using Groq API
- Automatic term/definition extraction
- Quality validation before saving

#### Database
- Indexes: `(userId, createdAt)`
- Index: `noteId` for finding by note

#### Validation Rules
- `term`: 1-200 characters
- `definition`: 1-1000 characters
- `difficulty`: one of [easy, medium, hard]
- `noteId`: Valid ObjectId (optional)

#### Viva Questions Focus
- Explain Groq API integration
- How is JSON response parsed safely?
- What if AI returns invalid format?
- Explain term/definition validation
- How are flashcards linked to notes?
- Explain study mode functionality

#### Deliverables
- ✅ Complete CRUD API for flashcards
- ✅ AI-powered generation endpoint
- ✅ Flashcard UI with pagination
- ✅ Study mode with flip animation
- ✅ Error handling for AI responses

---

### **Member 4: Quiz Module Lead**

**Primary Responsibility:** Quiz management with AI generation and grading

#### Backend Tasks
- **Routes:** `/api/quizzes/*`
- **Controller:** `quizController.js`
  - Create quiz (POST)
  - Read quizzes (GET all, paginated)
  - Read single quiz (GET by id)
  - Update quiz (PUT)
  - Delete quiz (DELETE)
  - **AI Generate:** POST `/api/quizzes/generate/:noteId`
  - **AI Grade:** POST `/api/quizzes/validate/:quizId`
- **Model:** `Quiz.js`
  - Questions array (embedded)
  - Question type (MCQ, short answer)
  - Correct answers
  - Passing score
- **AI Integration:**
  - Generate quiz questions from note content
  - Grade student answers using AI
  - Provide feedback on weak areas

#### Mobile Tasks
- **Screens:**
  - `QuizListScreen.js` - List available quizzes
  - `QuizAttemptScreen.js` - Take quiz (answer questions)
- **Features:**
  - Display questions one at a time or all at once
  - MCQ with radio buttons
  - Short answer with text input
  - Submit answers button
  - Score display with feedback
  - Show correct answers

#### AI Features
- Generate quiz questions from note content
- Evaluate student answers (MCQ + short answer)
- Identify weak areas
- Provide performance feedback

#### Database
- Indexes: `(userId, createdAt)`
- Index: `noteId` for finding by note

#### Validation Rules
- `title`: 2-200 characters
- `questions`: Array with at least 1 question
- `questionType`: mcq or shortanswer
- `options`: Required for MCQ
- `correctAnswer`: Required, must match options

#### Viva Questions Focus
- Explain quiz creation flow
- How does question generation work?
- Explain answer validation/grading
- How are MCQ and short answers handled differently?
- How is AI feedback generated?
- Explain score calculation

#### Deliverables
- ✅ Complete CRUD API for quizzes
- ✅ AI quiz generation endpoint
- ✅ AI answer grading endpoint
- ✅ Quiz attempt UI
- ✅ Results display with feedback

---

### **Member 5: Performance & Analytics Module Lead**

**Primary Responsibility:** Performance tracking and learning analytics

#### Backend Tasks
- **Routes:** `/api/performance/*`
- **Controller:** `performanceController.js`
  - Record quiz result (POST)
  - Get performance history (GET, paginated)
  - Get analytics/insights (GET)
  - Delete result (DELETE)
- **Model:** `Performance.js`
  - Quiz ID reference
  - Score and total questions
  - Percentage calculation
  - Weak areas tracking
  - Time taken
  - Attempt date

#### Mobile Tasks
- **Screens:**
  - `PerformanceScreen.js` - View performance data
- **Features:**
  - Display all quiz attempts (paginated)
  - Show average score
  - Show best/worst scores
  - Display weak areas
  - Show recent progress graph
  - Filter by date range (optional)

#### Analytics Features
- Average score calculation
- Performance trends over time
- Weak area identification
- Strong area recognition
- Progress visualization

#### Database
- Indexes: `(userId, attemptDate)`
- Index: `quizId` for quiz statistics

#### Validation Rules
- `quizId`: Valid ObjectId, required
- `score`: 0-100, required
- `totalQuestions`: Positive integer
- `weakAreas`: Array of strings (optional)

#### Viva Questions Focus
- How is analytics data calculated?
- Explain weak area identification
- How are trends displayed?
- Explain pagination for performance history
- How is average score computed?
- What insights can be derived?

#### Deliverables
- ✅ Performance recording API
- ✅ Performance history endpoint
- ✅ Analytics calculation logic
- ✅ Performance display UI
- ✅ Trend visualization

---

### **Member 6: Additional Modules (Study Plans + Resources) & Deployment Lead**

**Primary Responsibility:** Study plan management, resource management, and deployment

#### Part A: Study Plan Module

**Backend Tasks**
- **Routes:** `/api/studyplans/*`
- **Controller:** `studyPlanController.js`
  - Create study plan (POST)
  - Read study plans (GET all, paginated)
  - Read single plan (GET by id)
  - Update plan (PUT)
  - Delete plan (DELETE)
- **Model:** `StudyPlan.js`
  - Title, subject, description
  - Start/end dates
  - Duration in minutes
  - Status (active, completed, paused)
  - Progress percentage
  - Goals

**Mobile Tasks**
- **Screens:**
  - `StudyPlanScreen.js` - List study plans
  - `AddPlanScreen.js` - Create/edit plan form
- **Features:**
  - Date picker for start/end dates
  - Duration input
  - Status selector
  - Progress tracking
  - Edit/delete options

#### Part B: Resource Module

**Backend Tasks**
- **Routes:** `/api/resources/*`
- **Controller:** `resourceController.js`
  - Upload resource (POST with Multer)
  - Get all resources (GET, paginated)
  - Update resource (PUT)
  - Delete resource (DELETE)
- **Model:** `Resource.js`
  - File URL, filename, type
  - File size validation (10MB max)
  - Download count
  - Timestamps
- **Multer Setup:**
  - 10MB file size limit
  - Accept: PDF, JPG, PNG, GIF
  - Secure filename generation

**Mobile Tasks**
- **Screens:**
  - `ResourcesScreen.js` - List and upload resources
- **Features:**
  - File picker for upload
  - Display file list with metadata
  - Download/view file
  - Delete resource
  - Filter by file type

#### Part C: Deployment & Integration

**Responsibilities:**
1. **Backend Deployment**
   - Choose platform (Heroku, Railway, AWS)
   - Configure environment variables
   - Set up MongoDB Atlas connection
   - Configure CORS for frontend URLs
   - Test live endpoints

2. **Environment Configuration**
   - Create .env.example with all variables
   - Document all required settings
   - Set up different configs (dev, staging, prod)

3. **System Integration**
   - Ensure all modules work together
   - Test cross-module dependencies
   - Verify data relationships
   - Test complete user flow

4. **Documentation**
   - Create deployment guide
   - Document environment setup
   - API endpoint documentation (summarize)
   - System architecture diagram

5. **Testing**
   - Test deployed API
   - Verify mobile app connects to live API
   - Check file uploads
   - Test AI endpoints

#### Database
- Study Plan Indexes: `(userId, date)`, `(userId, status)`
- Resource Indexes: `(userId, createdAt)`, `(userId, fileType)`

#### Viva Questions Focus (Member 6)
- Explain deployment process
- How are environment variables configured?
- How do you connect to MongoDB Atlas?
- Explain CORS configuration
- How is file storage managed?
- How would you scale this application?
- Explain system integration points

#### Deliverables
- ✅ Study plan CRUD API
- ✅ Resource upload API
- ✅ Study plan UI screens
- ✅ Resource upload UI
- ✅ Deployed backend
- ✅ Environment configuration
- ✅ Deployment documentation

---

## 📋 Common Viva Questions (All Members)

### Module-Specific (20 marks per member)
1. Explain your controller logic in detail
2. Explain your data model/schema
3. How do you validate input for your module?
4. How do you handle errors in your module?
5. Show your route definitions and explain them

### Integration (10 marks per member)
1. How does your module integrate with other modules?
2. Explain dependencies with other entities
3. Show an example API call flow involving your module

### Backend & Database (10 marks per member)
1. Explain your Mongoose schema
2. What indexes did you add and why?
3. How do you filter data by userId?
4. Explain relationships with other models

### Mobile & API (10 marks per member)
1. How does mobile app call your endpoints?
2. How do you handle authentication in requests?
3. How are errors displayed to users?
4. Show pagination implementation (if applicable)

### Problem Solving (10 marks per member)
1. What if API returns invalid data?
2. How do you prevent duplicate uploads?
3. What happens on network error?
4. How would you handle concurrent requests?

---

## 🔄 Module Dependencies

```
Authentication (Member 1)
    ↓
    └─→ All other modules depend on auth

Notes (Member 2)
    ↓
    ├─→ Flashcard generation from note
    └─→ Quiz generation from note

Flashcards (Member 3)
    ├─→ Optional link to Note
    └─→ No other dependencies

Quizzes (Member 4)
    ├─→ Optional link to Note
    ├─→ Generates Performance records
    └─→ Links to Performance analytics

Performance (Member 5)
    └─→ Depends on Quiz results

Study Plans (Member 6A)
    └─→ Optional: Can link to Notes

Resources (Member 6B)
    └─→ Standalone module
```

---

## 📅 Development Timeline (Suggested)

### Week 1-2: Setup & Authentication
- Member 1: Authentication module
- Others: Set up backend/mobile projects

### Week 3-4: Core Modules
- Members 2-5: Start CRUD operations
- Test basic functionality

### Week 5-6: Integration & AI
- Add AI endpoints (Flashcard/Quiz generation)
- Integration testing
- Mobile UI refinement

### Week 7: Deployment & Testing
- Member 6: Deploy backend
- All members: Test against live API
- Final integration testing

### Week 8: Documentation & Viva Prep
- Complete documentation
- Prepare viva answers
- Final testing and bug fixes

---

## ✅ Submission Checklist

### Individual (Each Member)
- [ ] Backend code for module (GitHub)
- [ ] Mobile screens for module (GitHub)
- [ ] API endpoints tested
- [ ] Input validation implemented
- [ ] Error handling implemented
- [ ] Database schema created
- [ ] Indexes added
- [ ] Viva preparation (understand your module)

### Group
- [ ] All 6 modules integrated
- [ ] Backend deployed (live API)
- [ ] Mobile app connects to live API
- [ ] README.md created
- [ ] SYSTEM_ARCHITECTURE.md created
- [ ] API_DOCUMENTATION.md created
- [ ] DATABASE_SCHEMA.md created
- [ ] Deployment documentation created
- [ ] Live demo ready (using deployed backend)

---

## 🎓 Grading Criteria

### Code Quality (40 marks - Group)
- Implementation completeness
- Code organization
- Error handling
- Module ownership verification in Git

### Viva (60 marks - Individual)

| Criteria | Marks |
|----------|-------|
| Explaining own module in detail | 20 |
| Understanding integration with other modules | 10 |
| Backend & database concepts | 10 |
| Mobile & API interaction | 10 |
| Problem solving & debugging | 10 |

---

## 🔐 Important Rules

1. **Module Ownership:** Each member must own one complete module
2. **Viva Attendance:** All 6 members MUST attend viva
3. **Explanation:** If you can't explain your module → marks reduced
4. **Plagiarism:** Zero marks for copied code
5. **AI Tools:** Allowed for learning, not for full system generation
6. **Deployment:** Backend MUST be deployed (not localhost)

---

## 📞 Coordination Tips

1. **Weekly Meetings:** Sync up on progress
2. **Git Workflow:** Use branches per member/feature
3. **API Contract:** Define endpoints before coding
4. **Testing:** Test APIs together as features complete
5. **Documentation:** Document as you code, not after

---

**Last Updated:** April 18, 2026  
**Prepared for:** SE2020 Group Assignment

