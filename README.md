# Geo-Attend

A geo-fenced, biometric-verified attendance system for colleges — built as a React Native mobile app with an Express + Appwrite backend.

Students mark attendance only when physically inside the classroom (verified via GPS geofence and/or classroom WiFi BSSID). Faculty control the session lifecycle from their own dashboard.

---

## Features

**Students**
- Mark attendance with biometric authentication (fingerprint / Face ID)
- Presence verified by GPS geofence polygon and classroom WiFi BSSID
- OTP-based email verification on signup (college email only)
- Real-time active class detection, auto-refreshed every 30 seconds
- Attendance locked per session — cannot double-mark

**Faculty**
- Create and manage courses
- Start / stop a class session
- Enable attendance window for students
- View live present/absent counts
- Download session attendance report as CSV

---

## Tech Stack

**Mobile App** — React Native, Expo (SDK 52), Expo Router, NativeWind (TailwindCSS), TypeScript

**Data / Auth** — Appwrite (Cloud) — Databases, Auth

**Backend** — Node.js, Express, Nodemailer, node-appwrite

**Location** — expo-location, @turf/turf (geofence polygon check)

**Biometrics** — expo-local-authentication

---

## How It Works — End-to-End Flow

### Authentication Flow

```
User opens app
  └─→ LoginSelection screen — choose Student or Faculty
        ├─→ Student: Sign Up or Sign In
        │     Sign Up: name + email (@iiitdwd.ac.in only) + password + section
        │       └─→ Appwrite creates unverified document with OTP + 10-min expiry
        │             └─→ Backend sends OTP email via Nodemailer (Gmail SMTP)
        │                   └─→ verify-otp screen → match OTP → account active
        │     Sign In: email + password → queried against Appwrite Students collection
        └─→ Faculty: Sign In only (no self-registration)
              └─→ email + password → queried against Appwrite Faculty collection
```

Session is stored in `AsyncStorage` so users stay logged in across app restarts.

---

### Faculty Session Flow

```
Faculty Dashboard
  └─→ Loads all courses belonging to this faculty (via facultyId)
        └─→ Start Class button
              └─→ Calls backend: GET /teacher/on/:facultyId/:courseId
                    └─→ Backend checks: is any other class already active? (prevents overlap)
                          └─→ Sets course.isClassOn = true, course.startedAt = now
                                └─→ Faculty dashboard shows "Live" banner on that course
                                      └─→ Take Attendance button
                                            └─→ Calls POST /teacher/enableAttendance/:courseId
                                                  └─→ Sets course.isAttendanceEnabled = true
                                                        └─→ Students can now mark attendance
                                                              ...
                                      └─→ End Class button
                                            └─→ Calls GET /teacher/off/:courseId
                                                  └─→ Sets isClassOn = false, endedAt = now
                                                        └─→ Session saved locally as completed class
                                                              └─→ Downloadable as CSV report
```

---

### Student Attendance Flow

```
Student Dashboard (polls every 30 seconds)
  └─→ Fetches all courses with isClassOn = true
        └─→ Shows active class card with "Verify Presence" button
              Step 1 — Presence Verification:
                └─→ isStudentEligible() runs:
                      Android: checks classroom WiFi BSSID match OR GPS geofence
                      iOS:     checks GPS geofence only (no BSSID on iOS)
                        └─→ If eligible → biometric prompt (fingerprint / Face ID)
                              └─→ hasVerifiedPresence = true
                                    └─→ Button changes to "Attendance Not Started" (waits for faculty)

              Step 2 — Mark Attendance (after faculty enables):
                └─→ Backend polls: GET /student/classStatus/:courseId
                      └─→ course.isAttendanceEnabled = true → button becomes "Mark Attendance"
                            └─→ Tap → biometric prompt again
                                  └─→ Creates Attendance record in Appwrite:
                                        { Name, Email, isPresent: true, Created_At, Course_Code }
                                          └─→ Stored locally in AsyncStorage to prevent re-marking
                                                └─→ Button shows "Attendance Marked ✓"
```

---

### Presence Verification Logic (Android vs iOS)

| Check | Android | iOS |
|-------|---------|-----|
| WiFi BSSID match | ✅ primary check | ❌ not available |
| GPS geofence (turf.js polygon) | ✅ fallback | ✅ only method |
| Biometric (fingerprint / Face ID) | ✅ required | ✅ required |

The classroom geofence is defined as a polygon of GPS coordinates hardcoded in the student home screen. BSSID allowlist is also hardcoded per course (`CLASSROOM_WIFI_CONFIG`).

---

## Project Structure

```
Geo-Attend/
├── app/                        # Expo Router screens
│   ├── _layout.tsx             # Root layout, font loading, GlobalProvider wrapping
│   ├── LoginSelection.tsx      # Choose Student or Faculty
│   ├── sign-in.tsx             # Login for both roles
│   ├── sign-up.tsx             # Student registration only
│   ├── verify-otp.tsx          # OTP verification after signup
│   ├── page.tsx                # Splash / redirect page
│   ├── subjects/[id].tsx       # Subject detail page
│   │
│   ├── (root)/                 # Student section (protected)
│   │   ├── _layout.tsx
│   │   ├── allsubjects.tsx
│   │   └── (tabs)/
│   │       ├── index.tsx       # Student home — geofence, WiFi check, attendance marking
│   │       └── profile.tsx
│   │
│   └── (faculty)/              # Faculty section (protected)
│       ├── _layout.tsx
│       ├── create-course.tsx   # Form to create a new course
│       └── (tabs)/
│           ├── index.tsx       # Faculty home — session management, attendance control
│           ├── attendance-details.tsx  # Live attendance view with present/absent lists
│           └── profile.tsx
│
├── backend/                    # Express server
│   ├── main.js                 # Entry point — CORS, routes, OTP email endpoint
│   ├── config/appwrite.js      # node-appwrite client + collection IDs
│   ├── routes/
│   │   ├── index.route.js      # Mounts all sub-routers
│   │   ├── teacher.route.js    # /teacher/* routes
│   │   ├── student.route.js    # /student/* routes
│   │   └── attendance.js       # Attendance routes
│   └── controller/
│       ├── teacher.controller.js   # Class on/off, attendance enable/disable, course CRUD
│       └── attendance.controller.js
│
├── lib/
│   ├── appwrite.ts             # react-native-appwrite client — all DB operations
│   ├── global-provider.tsx     # React Context — user state, session, login/logout
│   ├── useAppwrite.ts          # Generic fetch hook wrapping Appwrite calls
│   ├── emailService.ts         # OTP email helper
│   └── types.ts                # Shared TypeScript interfaces
│
├── components/
│   ├── Cards.tsx
│   ├── CustomToast.tsx
│   ├── CustomTouchable.tsx
│   ├── Filters.tsx
│   ├── Subjects.tsx
│   └── search.tsx
│
├── constants/
│   ├── data.ts
│   ├── icons.ts
│   ├── images.ts
│   └── subjectsData.ts
│
└── utils/
    ├── Dimensions.ts
    └── timeUtils.ts
```

---

## Appwrite Collections

| Collection | Key Fields |
|------------|-----------|
| **Students** | email, password, name, class (section), semester, verified, otp, otpExpiry |
| **Faculty** | email, password, name |
| **Courses** | courseId, courseName, className, facultyId, isClassOn, isAttendanceEnabled, startedAt, endedAt |
| **Attendance** | Name, Email, isPresent, Created_At, Course_Code |

---

## Backend API

Server runs on port `3030` by default.

### OTP

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/send-otp` | Send OTP email to student. Body: `{ email, otp }` |

### Teacher Routes (`/teacher`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/teacher/on/:id/:courseId` | Start a class session. Prevents overlap if another class is active |
| GET | `/teacher/off/:courseId` | End a class session |
| GET | `/teacher/classStatus/:courseId` | Check if a specific course is currently active |
| POST | `/teacher/create-course` | Create a new course |
| POST | `/teacher/enableAttendance/:courseId` | Open attendance window for students |
| POST | `/teacher/disableAttendance/:courseId` | Close attendance window |

### Student Routes (`/student`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/student/classStatus/:courseId` | Polls `isAttendanceEnabled` flag for a course |

---

## Getting Started

### Prerequisites

- Node.js 18+
- Expo CLI (`npm install -g expo-cli`)
- An [Appwrite Cloud](https://cloud.appwrite.io) project with the collections listed above
- A Gmail account with an App Password for SMTP

---

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Geo-Attend.git
cd Geo-Attend
```

---

### 2. Frontend (Mobile App)

```bash
npm install
```

Create a `.env` file in the root:

```env
EXPO_PUBLIC_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
EXPO_PUBLIC_APPWRITE_PROJECT_ID=your_project_id
EXPO_PUBLIC_APPWRITE_DATABASE_ID=your_database_id
EXPO_PUBLIC_STUDENT_COLLECTION_ID=your_students_collection_id
EXPO_PUBLIC_FACULTY_COLLECTION_ID=your_faculty_collection_id
EXPO_PUBLIC_SERVER_ENDPOINT=http://your-backend-ip:3030
```

Start the app:

```bash
npx expo start          # scan QR with Expo Go
npx expo run:android    # build for Android
npx expo run:ios        # build for iOS
```

---

### 3. Backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:

```env
PORT=3030
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASSWORD=your_gmail_app_password
```

Start the server:

```bash
node main.js
```

---

## Key Design Decisions

- **No backend for auth** — login/signup is done directly from the app via the Appwrite SDK (`react-native-appwrite`). The Express backend only handles class session control and email delivery.
- **Attendance stored in Appwrite** — each attendance mark is a document, making it queryable and persistent without any custom database.
- **Dual verification on Android** — WiFi BSSID is the primary classroom check; GPS geofence is the fallback. On iOS, only GPS is available due to platform restrictions.
- **Attendance window** — even if a student is inside the classroom, they cannot mark attendance until the faculty explicitly opens the attendance window (`isAttendanceEnabled`). This prevents pre-marking.
- **Session-scoped attendance** — `AsyncStorage` tracks whether attendance was marked in the current class session (compared against `startedAt` timestamp), not just "ever today".

---

## Notes

- Only `@iiitdwd.ac.in` email addresses are accepted during student signup.
- Faculty accounts must be created directly in the Appwrite Faculty collection (no self-registration).
- The classroom GPS polygon and WiFi BSSID allowlist are currently hardcoded in `app/(root)/(tabs)/index.tsx`. Update these values to match your physical classroom.
