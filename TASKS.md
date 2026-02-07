# Project Roadmap: EduNest

## 🔐 1. LOGIN → ROLE GATEWAY (COMMON)
- [x] Single entry point (College email / Roll number)
- [x] Backend validates user
- [x] Auto-detect role (student/teacher)
- [x] Automatic redirection (No role selection screen)

## 🎓 STUDENT FLOW

### 🏠 2. STUDENT DASHBOARD (HOME)
- [x] Top Section: Attendance %
- [x] Today’s class status (Present/Absent/Upcoming)
- [x] Main Actions: Join Classroom, Attendance Insights, AI Summaries, Events

### 🏫 3. CLASSROOM FEED (ROOM VIEW)
- [x] "RedBus seat view" layout
- [x] Teacher name, Topic, Time & duration
- [x] Room UI with Emoji heads (Green=Present, Red=Absent)
- [x] Scrollable timeline

### 📸 4. QR + GEO ATTENDANCE (STUDENT SIDE)
- [x] In-app camera opens for scanning
- [x] QR validity check (time-based)
- [x] Location check (geo fence)
- [x] Instant confirmation or error

### 📊 5. ATTENDANCE INSIGHTS (STUDENT)
- [x] Attendance percentage view
- [x] Impact of today's class
- [x] Weekly/Monthly breakdown
- [x] Missed classes list with reasons

### 🤖 6. AI HELP FOR ABSENTEES
- [x] Triggered when marked absent
- [x] Shows Topic name and Teacher notes
- [x] AI-generated summary for revision

### 📚 7. TOPIC-WISE AI SUMMARY (STUDENT)
- [x] Subject > List of topics
- [x] AI-generated explanation for each topic
- [x] Linked class dates

### 🗓️ 8. EVENTS & ABL TEAM FLOW (STUDENT)
- [x] Student event proposal (Hackathon, Workshop, etc.)
- [x] ABL Team selection logic (Red, Blue, Green, Purple)
- [x] Rule: Same activity cannot be selected twice

### 📜 9. ATTENDANCE SCAN HISTORY (STUDENT)
- [x] Class-wise list: Date, Time, Scan status
- [x] Transparent proof

## 🧑‍🏫 TEACHER FLOW

### 🏠 10. TEACHER DASHBOARD
- [x] Today’s classes
- [x] Attendance overview
- [x] Pending event approvals
- [x] Quick actions: Generate QR, Create Session, Upload Review

### 📸 11. QR + GEO ATTENDANCE (TEACHER SIDE)
- [x] Generate Time-bound QR
- [x] Live count of students marked present
- [x] Auto-expire and lock attendance

### 🤖 12. AI SESSION / TOPIC CREATOR (TEACHER)
- [x] Input topic name -> AI generates summary & key points
- [x] Teacher reviews and shares

### 🧠 13. POST-CLASS AI REVIEW (TEACHER)
- [x] Upload class audio/video or input rating
- [x] AI processes summary, engagement, improvement suggestions

### 📋 14. ATTENDANCE SCAN HISTORY (TEACHER)
- [x] Select class -> View Total, Present, Absent
- [x] Drill-down into individual logs

## 📱 15. MOBILE-FIRST NAVIGATION FLOW
- [x] Bottom navigation (Home → Class → Attendance → AI / Events)
- [x] Smooth slide-ups
- [x] Responsive design
