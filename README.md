# SAGE Learning Platform — Full Project Blueprint

> **Shastry Associates Global Enterprises (SAGE)**
> A Coursera-style e-learning platform for RF, Microwave, and Wireless Engineering education.
> Website reference: https://shastryassociates.com

---

## Brand Identity

| Property | Value |
|---|---|
| Primary Color | Orange `#E8650A` |
| Dark / Navy | `#0D1B2E` |
| Navy Mid | `#1A2F4A` |
| Orange Light | `#FFF0E6` |
| White | `#FFFFFF` |
| Logo Shape | Orange Hexagon |
| Tagline | "Striving for excellence in providing knowledge, skills, and solutions" |
| Primary Font (Headings) | Merriweather |
| Body Font | Plus Jakarta Sans |

---

## Tech Stack

### Frontend
- React 19 (Vite)
- Tailwind CSS v4
- React Router DOM v7
- Framer Motion
- TanStack React Query v5
- Lucide React (icons)
- Zustand (state management)
- React Hot Toast
- Recharts (analytics charts)
- Zod (form validation)
- Axios

### Backend
- Node.js + Express
- MongoDB + Mongoose
- JWT Authentication
- Bcrypt (password hashing)
- Multer (file uploads)
- Cloudinary (video/image hosting)
- Razorpay (payments)
- Nodemailer (emails)
- Express Rate Limit
- Helmet (security headers)

### Dev Tools
- ESLint + Prettier
- Vite proxy for local API calls

---

## Folder Structure

```
sage-platform/
├── web-app/                        # React Frontend (Vite)
│   ├── public/
│   │   └── images/
│   │       └── sage-logo.png
│   ├── src/
│   │   ├── components/             # All UI components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── CourseCard.jsx
│   │   │   ├── CourseGrid.jsx
│   │   │   ├── HeroSection.jsx
│   │   │   ├── CategoryBar.jsx
│   │   │   ├── SearchResults.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Signup.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── MarketingLandingPage.jsx
│   │   │   ├── LandingPage.jsx       # Authenticated home/catalog
│   │   │   ├── CoursePage.jsx        # Individual course detail
│   │   │   ├── VideoPlayer.jsx
│   │   │   ├── CourseProgress.jsx
│   │   │   ├── Dashboard.jsx         # Student dashboard
│   │   │   ├── MyLearning.jsx
│   │   │   ├── AccountSettings.jsx
│   │   │   ├── InstructorProfile.jsx
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── AboutUs.jsx
│   │   │   ├── ContactUs.jsx
│   │   │   ├── LoadingScreen.jsx
│   │   │   ├── ScrollToTop.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── layouts/
│   │   │   ├── MainLayout.jsx        # Authenticated layout (Navbar + Footer)
│   │   │   └── PublicLayout.jsx      # Public layout (minimal header)
│   │   ├── pages/
│   │   │   └── CourseListPage.jsx
│   │   ├── hooks/
│   │   │   ├── useDebounce.js
│   │   │   └── useCourseProgress.js
│   │   ├── store/
│   │   │   └── enrollmentStore.js    # Zustand store for enrollments
│   │   ├── utils/
│   │   │   ├── api.js                # Axios instance
│   │   │   ├── apiBaseUrl.js
│   │   │   ├── routes.js
│   │   │   └── categoryIcons.js
│   │   ├── AuthContext.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env.example
│   ├── vite.config.js
│   ├── package.json
│   └── vercel.json
│
├── src/                             # Node.js Backend
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── course.controller.js
│   │   ├── enrollment.controller.js
│   │   ├── progress.controller.js
│   │   ├── payment.controller.js
│   │   ├── user.controller.js
│   │   ├── review.controller.js
│   │   ├── category.controller.js
│   │   └── analytics.controller.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Course.js
│   │   ├── Enrollment.js
│   │   ├── Progress.js
│   │   ├── Payment.js
│   │   ├── Review.js
│   │   ├── Category.js
│   │   └── OtpToken.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── course.routes.js
│   │   ├── enrollment.routes.js
│   │   ├── progress.routes.js
│   │   ├── payment.routes.js
│   │   ├── user.routes.js
│   │   ├── review.routes.js
│   │   ├── category.routes.js
│   │   └── analytics.routes.js
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   ├── validate.middleware.js
│   │   ├── multer.middleware.js
│   │   └── rateLimit.middleware.js
│   ├── validations/
│   │   ├── auth.validation.js
│   │   └── course.validation.js
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── cloudinary.service.js
│   │   └── email.service.js
│   ├── utils/
│   │   ├── ApiResponse.js
│   │   ├── ApiError.js
│   │   └── asyncHandler.js
│   ├── db/
│   │   └── index.js
│   ├── app.js
│   ├── index.js
│   └── constants.js
├── scripts/
│   ├── seed.js
│   ├── seed-users.js
│   └── seed-courses.js
├── .env.example
├── package.json
└── README.md
```

---

## Routes Map

### Frontend Routes
| Path | Component | Access |
|---|---|---|
| `/` | MarketingLandingPage | Public |
| `/courses` | LandingPage | Public |
| `/courses/category/:name` | LandingPage (filtered) | Public |
| `/course/:id` | CoursePage | Public |
| `/search` | SearchResults | Public |
| `/about` | AboutUs | Public |
| `/contact-us` | ContactUs | Public |
| `/login` | Login | Public |
| `/signup` | Signup | Public |
| `/forgot-password` | ForgotPassword | Public |
| `/dashboard` | Dashboard | Protected (Student) |
| `/my-learning` | MyLearning | Protected (Student) |
| `/account/settings` | AccountSettings | Protected (Student) |
| `/admin/*` | AdminDashboard | Protected (Admin) |

### Backend API Routes
| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/auth/logout` | Logout |
| POST | `/api/auth/forgot-password` | Send OTP |
| POST | `/api/auth/reset-password` | Reset with OTP |
| GET | `/api/courses` | List all courses (paginated) |
| GET | `/api/courses/:id` | Get course detail |
| POST | `/api/courses` | Create course (Admin) |
| PUT | `/api/courses/:id` | Update course (Admin) |
| DELETE | `/api/courses/:id` | Delete course (Admin) |
| GET | `/api/categories` | List categories |
| POST | `/api/enrollments` | Enroll in course |
| GET | `/api/enrollments/my` | My enrollments |
| GET | `/api/progress/:courseId` | Get progress |
| POST | `/api/progress/:courseId/lesson/:lessonId` | Mark lesson complete |
| POST | `/api/payments/order` | Create Razorpay order |
| POST | `/api/payments/verify` | Verify payment |
| GET | `/api/users/me` | Get my profile |
| PUT | `/api/users/me` | Update profile |
| GET | `/api/reviews/:courseId` | Get course reviews |
| POST | `/api/reviews/:courseId` | Submit review |
| GET | `/api/analytics/overview` | Admin analytics |

---

## Data Models

### User
```js
{
  name: String,
  email: String (unique),
  password: String (hashed),
  avatar: String,
  role: enum['student', 'instructor', 'admin'],
  enrolledCourses: [ObjectId ref Course],
  bio: String,
  createdAt: Date
}
```

### Course
```js
{
  title: String,
  description: String,
  thumbnail: String,
  category: ObjectId ref Category,
  instructor: ObjectId ref User,
  price: Number,
  originalPrice: Number,
  level: enum['Beginner', 'Intermediate', 'Advanced'],
  duration: String,
  totalLectures: Number,
  language: String,
  tags: [String],
  curriculum: [
    {
      sectionTitle: String,
      lessons: [
        {
          title: String,
          videoUrl: String,
          duration: String,
          isPreview: Boolean
        }
      ]
    }
  ],
  rating: Number,
  totalStudents: Number,
  isBestseller: Boolean,
  isPublished: Boolean,
  createdAt: Date
}
```

### Enrollment
```js
{
  student: ObjectId ref User,
  course: ObjectId ref Course,
  paymentId: String,
  enrolledAt: Date,
  completedAt: Date
}
```

### Progress
```js
{
  student: ObjectId ref User,
  course: ObjectId ref Course,
  completedLessons: [String],
  percentComplete: Number,
  lastAccessedAt: Date
}
```

### Review
```js
{
  course: ObjectId ref Course,
  student: ObjectId ref User,
  rating: Number (1-5),
  comment: String,
  createdAt: Date
}
```

---

## Environment Variables

### Frontend (`web-app/.env`)
```
VITE_API_BASE_URL=http://localhost:8014/api
```

### Backend (`.env`)
```
PORT=8014
MONGO_URI=mongodb://localhost:27017/sage-platform
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRES_IN=7d
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
CLIENT_URL=http://localhost:5173
```

---

## Build Phases

---

### PHASE 1 — Frontend Foundation (Week 1)

**Goal:** Get a fully working, beautiful marketing site running locally with no backend needed.

#### Step 1: Initialize project
```bash
npm create vite@latest web-app -- --template react
cd web-app
npm install react-router-dom axios @tanstack/react-query framer-motion lucide-react react-hot-toast recharts zustand zod
npm install -D tailwindcss @tailwindcss/vite prettier prettier-plugin-tailwindcss
```

#### Step 2: Configure Tailwind & Fonts
- Set up `index.css` with SAGE brand colors as CSS variables
- Import Google Fonts: Merriweather + Plus Jakarta Sans

#### Step 3: Build these components in order
1. `LoadingScreen.jsx` — Animated SAGE hexagon spinner
2. `ScrollToTop.jsx` — Resets scroll on route change
3. `Footer.jsx` — Links, contact, copyright
4. `Navbar.jsx` — Sticky nav, SAGE logo, search bar, login/signup buttons
5. `MarketingLandingPage.jsx` — Hero, categories, featured courses, why SAGE, testimonials
6. `Login.jsx` — Email + password form
7. `Signup.jsx` — Name, email, password form
8. `AuthContext.jsx` — Mock auth context (no real API yet, use localStorage)
9. `App.jsx` — Router with all routes wired up

#### Step 4: Wire up mock data
Create `src/utils/mockData.js` with:
- 8 course categories (RF, Microwave, Wireless, Antennas, Signals, Circuits, Biomedical, MMICs)
- 12 sample courses with title, instructor, rating, students, price, thumbnail, level, duration
- 3 sample instructor profiles
- 3 student testimonials

#### Deliverable
A fully browsable marketing site at `localhost:5173` with working navigation, course cards, login/signup forms (mock only), responsive on mobile and desktop.

---

### PHASE 2 — Full Frontend (Week 2)

**Goal:** Build all authenticated pages using mock data. Zero backend needed.

#### Components to build
1. `MainLayout.jsx` — Navbar + Footer wrapper for authenticated pages
2. `PublicLayout.jsx` — Minimal wrapper for public pages
3. `LandingPage.jsx` — Course catalog with search, filter by category/level/price
4. `CourseCard.jsx` — Reusable card with thumbnail, rating, price, enroll CTA
5. `CoursePage.jsx` — Full course detail: description, curriculum accordion, instructor bio, reviews, enroll button
6. `VideoPlayer.jsx` — Embedded video player (use YouTube embed for mock)
7. `Dashboard.jsx` — Student dashboard: enrolled courses, progress bars, recent activity
8. `MyLearning.jsx` — List of enrolled courses with progress
9. `SearchResults.jsx` — Live search with filters
10. `CategoryBar.jsx` — Horizontal scrollable category pills
11. `CourseProgress.jsx` — Progress tracker component
12. `AccountSettings.jsx` — Update profile, avatar upload
13. `AboutUs.jsx` — SAGE story, team, mission
14. `ContactUs.jsx` — Contact form

#### State management
- `enrollmentStore.js` (Zustand): tracks which courses user is enrolled in
- `AuthContext.jsx`: extended with enroll/unenroll actions

#### Deliverable
Complete navigable frontend. All pages functional with mock data. Student can "enroll" in courses, track progress (stored in localStorage), browse catalog, search.

---

### PHASE 3 — Backend Setup (Week 3)

**Goal:** Get the Node.js/Express/MongoDB backend running locally.

#### Step 1: Initialize backend
```bash
npm init -y
npm install express mongoose dotenv bcryptjs jsonwebtoken cors helmet express-rate-limit multer nodemailer
npm install -D nodemon
```

#### Step 2: Build in this order
1. `src/db/index.js` — MongoDB connection
2. `src/utils/ApiResponse.js`, `ApiError.js`, `asyncHandler.js`
3. `src/app.js` — Express app, CORS, Helmet, rate limiting
4. `src/index.js` — Entry point, starts server
5. All Models (User, Course, Category, Enrollment, Progress, Review, Payment)
6. Auth middleware
7. Auth routes + controllers (register, login, logout, forgot/reset password)
8. Category routes + controllers
9. Course routes + controllers (CRUD, pagination, search, filter)
10. Enrollment routes + controllers
11. Progress routes + controllers
12. Review routes + controllers
13. User routes + controllers (profile, avatar upload)
14. Payment routes (Razorpay integration)
15. Analytics routes (admin only)

#### Step 3: Seed the database
Run `scripts/seed.js` to populate:
- 3 admin/instructor accounts
- 50 student accounts
- 8 categories
- 20 courses with full curriculum data
- 200 enrollments
- 300 progress records

#### Deliverable
Backend running at `localhost:8014`. All API endpoints tested via Postman or Thunder Client. Auth working with JWT. Seeded with realistic data.

---

### PHASE 4 — Connect Frontend to Backend (Week 4)

**Goal:** Replace all mock data with real API calls.

#### Step 1: Axios setup
Configure `src/utils/api.js`:
- Base URL from env
- Attach JWT token from localStorage to every request
- Interceptor to handle 401 (redirect to login)

#### Step 2: Replace mock data one page at a time
1. Auth (Login/Signup/Logout) — real JWT
2. Course catalog — paginated API with filters
3. Course detail page — fetch by ID
4. Search — debounced API call
5. Enrollment — POST to API, show success toast
6. Progress tracking — sync to backend on lesson complete
7. Dashboard — fetch enrolled courses + progress
8. Reviews — fetch + submit

#### Step 3: TanStack React Query
Wrap all data fetches with `useQuery` and `useMutation` for:
- Automatic caching
- Loading/error states
- Background refetch
- Optimistic updates on enrollment

#### Step 4: Performance for 100+ concurrent users
- Add pagination (12 courses per page)
- Debounce search input (300ms delay)
- React Query stale time: 5 minutes for categories, 1 minute for courses
- Backend: add indexes on Course (category, level, price, title text search)
- Backend: enable MongoDB connection pooling (max 10 connections)
- Backend: add rate limiting (100 requests/15 min per IP)
- Use `Promise.all` for parallel API calls where possible

#### Deliverable
Fully connected full-stack app. Real users can register, log in, browse courses, enroll, watch lectures, track progress.

---

### PHASE 5 — Polish & Deploy (Week 5)

#### Frontend Deploy (Vercel)
1. Add `vercel.json` to web-app:
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```
2. Push to GitHub
3. Connect repo to Vercel
4. Set env variable: `VITE_API_BASE_URL=https://your-backend.onrender.com/api`

#### Backend Deploy (Render)
1. Create `Procfile`: `web: node src/index.js`
2. Push to GitHub
3. Connect repo to Render (free tier)
4. Set all env variables in Render dashboard
5. Use MongoDB Atlas (free tier) for production database

#### Final checklist
- [ ] Mobile responsive on all pages
- [ ] Loading skeletons on course cards
- [ ] Error boundaries on all routes
- [ ] 404 page
- [ ] SEO meta tags on key pages
- [ ] Favicon: SAGE hexagon
- [ ] All forms have validation (Zod)
- [ ] Toast notifications on success/error
- [ ] Admin dashboard shows enrollment + revenue analytics

---

## Key Components Reference

### Navbar.jsx
- Sticky, navy background
- SAGE hexagon logo + "SAGE" text
- Nav links: Courses, Tutorials, Workshops, Training, Consulting
- Search bar (live search, debounced 300ms)
- Login / Sign Up buttons (when logged out)
- Avatar + name + logout (when logged in)
- Mobile: hamburger menu

### MarketingLandingPage.jsx sections
1. Hero — dark navy background, headline, subheadline, search bar, CTA buttons
2. Stats bar — total students, courses, instructors, countries
3. Course categories — icon grid (8 categories)
4. Featured courses — 6 course cards grid
5. Why SAGE — 3 feature cards (Expert Instructors, Flexible Learning, Certifications)
6. Testimonials — 3 student reviews
7. CTA banner — "Start Learning Today" with signup button
8. Footer

### CourseCard.jsx props
```js
{
  id, title, instructor, instructorTitle,
  rating, students, price, originalPrice,
  thumbnail, level, duration, lectures,
  isBestseller, category
}
```

### AuthContext values
```js
{
  user,           // null or user object
  loading,        // boolean
  isAdmin,        // boolean
  login(email, password),
  logout(),
  signup(name, email, password)
}
```

---

## Important Instructions for AI

- Always use **Tailwind CSS v4** utility classes — no custom CSS unless absolutely necessary
- Always use **framer-motion** for page transitions and card hover animations
- Use **lucide-react** for all icons — no other icon library
- Every API call must use **TanStack React Query** — no plain useEffect fetches
- Forms must validate with **Zod** before submitting
- Use **react-hot-toast** for all success/error notifications
- Colors: ONLY use `#E8650A` (orange), `#0D1B2E` (navy), white, and slate-* shades
- All protected routes must check `AuthContext` — redirect to `/login` if not authenticated
- Admin routes must also check `isAdmin === true`
- Backend responses must always use `ApiResponse` and `ApiError` utility classes
- All async controllers must be wrapped in `asyncHandler`
- Never hardcode API URLs — always use `import.meta.env.VITE_API_BASE_URL`
- Seed scripts must generate realistic RF/microwave engineering course content

---

*Built for SAGE (Shastry Associates Global Enterprises) — info@shastryassociates.com*
