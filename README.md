# CourseMania - E-Learning Platform

A full-stack MERN e-learning platform for course creation, enrollment, and interactive learning experiences.

[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![React](https://img.shields.io6.28A0E?style=for-the-badge&logo=react)]
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript)]
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js)]
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite)]

## Overview

CourseMania is a comprehensive e-learning platform that enables instructors to create and manage courses, while learners can discover, enroll, and complete courses with interactive assignments and quizzes. The platform supports multiple user roles (Learner, Instructor, Admin) with role-specific dashboards and features.

## Key Features

- **Multi-Role Authentication**: Separate login/signup flows for Learners, Instructors, and Admins with JWT-based authentication
- **Course Management**: Instructors can create, update, and delete courses with chapters and subchapters
- **Interactive Learning**: Assignments and quizzes with submission and grading functionality
- **Wishlist & Cart**: Learners can save courses to wishlist and add courses to cart for enrollment
- **Reviews & Ratings**: Learners can rate and review courses after enrollment
- **Progress Tracking**: Student progress is tracked through course completion
- **Admin Dashboard**: Centralized administration for user management and course subscriptions

## Tech Stack & Architecture

```
.
├── backend/
│   ├── src/
│   │   ├── config/           # Database & file upload config
│   │   ├── constants/        # Status codes & file types
│   │   ├── controller/       # Business logic handlers
│   │   ├── middleware/       # Auth & validation middleware
│   │   ├── model/            # Mongoose models
│   │   ├── repository/       # Data access layer
│   │   ├── routes/           # API route definitions
│   │   ├── service/          # Business services
│   │   └── app.ts            # Server entry point
│   ├── .env                  # Environment variables
│   └── package.json          # Dependencies & scripts
└── frontend/
    ├── public/               # Static assets
    ├── src/
    │   ├── components/       # UI components (Atoms/Molecules/Organisms)
    │   ├── hooks/            # Custom React hooks
    │   ├── pages/            # Page-level components
    │   ├── services/         # API client services
    │   ├── store/            # Redux/Zustand state management
    │   └── App.tsx           # Main application router
    └── package.json          # Dependencies & scripts
```

## Prerequisites

- **Node.js** v16+ (LTS recommended)
- **npm** v8+ or **yarn** v1.22+
- **MongoDB** (local instance or MongoDB Atlas)
- **Git** v2.25+

## Local Setup

```bash
# Clone the repository
git clone <repository-url>
cd coursemania-mern

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Set up environment variables (see Environment Variables section)

# Start backend (port 8000)
cd ../backend
npm run dev

# Start frontend (port 5173)
cd ../frontend
npm run dev
```

The application will be available at:
- Frontend: http://localhost:5173
- Backend API: http://localhost:8000/api

## Environment Variables

### Backend (`.env`)

| Variable | Description | Default Value |
|----------|-------------|---------------|
| `DATABASE_URL` | MongoDB connection string | mongodb+srv://... |
| `JWT_SECRET` | Secret key for JWT signing | my-secret-key-json-webtoken |
| `JWT_EXPIRES_IN` | JWT token expiration | 6h |
| `REFRESH_EXPIRE` | Refresh token expiration | 7d |
| `SECRET_KEY` | Application secret key | This-Is-My-Secret |
| `JWT_EXPIRE` | Access token expiration | 1d |
| `PORT` | Backend server port | 8000 |
| `FRONTEND_URL` | Frontend URL for CORS | http://localhost:5173 |

### Frontend (`.env`)

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `VITE_BACKEND` | Backend API base URL | http://127.0.0.1:8000 |

## API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/login/learner` | Learner login | ❌ |
| POST | `/sign-up/learner` | Learner registration | ❌ |
| POST | `/login/instructor` | Instructor login | ❌ |
| POST | `/sign-up/instructor` | Instructor registration | ❌ |
| POST | `/login/admin` | Admin login | ❌ |
| POST | `/sign-up/admin` | Admin registration | ❌ |
| POST | `/whoami` | Refresh token | ✅ |
| GET | `/all-users` | Get all users | ✅ |
| GET | `/all-learners` | Get all learners | ✅ |
| GET | `/all-instructors` | Get all instructors | ✅ |
| GET | `/detail/:id` | Get user by ID | ✅ |

### Course Routes (`/api/courses`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all courses | ❌ |
| GET | `/:id` | Get course by ID | ❌ |
| POST | `/add` | Create new course | ✅ (Instructor) |
| POST | `/update/:id` | Update course | ✅ (Instructor) |
| DELETE | `/:id` | Delete course | ✅ (Instructor) |

### Chapter Routes (`/api/courses/chapters`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all chapters | ❌ |
| GET | `/:id` | Get chapter by ID | ❌ |
| POST | `/add` | Add chapter to course | ✅ (Instructor) |
| PATCH | `/update/:id` | Update chapter | ✅ (Instructor) |
| DELETE | `/delete/:id` | Delete chapter | ✅ (Instructor) |

### Quiz Routes (`/api/quiz`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all quizzes | ❌ |
| GET | `/:id` | Get quiz by ID | ❌ |
| POST | `/add` | Create quiz | ✅ (Instructor) |
| POST | `/add-to-chapter` | Add quiz to chapter | ✅ (Instructor) |
| POST | `/add-to-sub-chapter` | Add quiz to subchapter | ✅ (Instructor) |
| PATCH | `/update/:id` | Update quiz | ✅ (Instructor) |

### Assignment Routes (`/api/assignment`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all assignments | ❌ |
| GET | `//:id` | Get assignment by ID | ❌ |
| POST | `/add` | Create assignment | ❌ |
| POST | `/add-to-chapter` | Add assignment to chapter | ❌ |
| POST | `/add-to-sub-chapter` | Add assignment to subchapter | ❌ |
| PATCH | `/update/:id` | Update assignment | ❌ |

### Submission Routes (`/api/submission`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/create` | Create submission | ✅ (Learner) |
| POST | `/submit` | Submit assignment | ✅ (Learner) |
| PATCH | `/answer/:quizId/:questionId` | Add answer | ✅ (Learner) |

### Cart Routes (`/api/cart`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all carts | ❌ |
| GET | `/:id` | Get learner's cart | ✅ (Learner) |
| POST | `/add-product-to-cart/:id` | Add course to cart | ✅ (Learner) |
| PATCH | `/remove-from-cart/:id` | Remove course from cart | ✅ (Learner) |

### Wishlist Routes (`/api/wishlist`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all wishlists | ❌ |
| GET | `/:id` | Get learner's wishlist | ✅ (Learner) |
| POST | `/add-course-to-wishlist/:id` | Add course to wishlist | ✅ (Learner) |
| PATCH | `/remove-course-from-wishlist/:id` | Remove from wishlist | ✅ (Learner) |

### Review Routes (`/api/review`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getall` | Get all reviews | ❌ |
| GET | `/get-review-by-courseId/:id` | Get reviews for course | ❌ |
| POST | `/add-review/:id` | Add review | ✅ (Learner) |
| PATCH | `/remove-review/:id` | Delete review | ✅ (Learner) |
| PATCH | `/update-review/:id` | Update review | ✅ (Learner) |

## Development Scripts

### Backend

```bash
npm run dev      # Start development server with nodemon
npm run start    # Start production server
```

### Frontend

```bash
npm run dev      # Start Vite dev server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.