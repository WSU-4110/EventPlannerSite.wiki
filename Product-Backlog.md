# 📌 Product Backlog – Event Planner Website

This backlog tracks the current status and priority of all major features and tasks based on the Software Requirements Specification (SRS). Features are prioritized for MVP delivery and continuous improvement.

---

## 🚀 Functional Requirements

| Feature | Priority | Status | Notes |
|--------|----------|--------|-------|
| FR1: Event Creation Tool | High | ✅ Completed | Users can create events with title, date, time, location, description |
| FR2: Event Management Dashboard | High | 🔄 In Progress | Edit and delete not fully functional |
| FR3: User Registration & Login | High | ✅ Completed | Uses Firebase Authentication |
| FR4: Event Resources Section | Medium | 🔄 In Progress| UI & Firestore upload logic needed |
| FR5: Agenda Creation | Medium | ⏸ Postponed | May be included post MVP |
| FR6: Social Media Integration | Low | ✅ Completed | Shareable links added |
| FR7: Event Photo Gallery | Low | ⏸ Postponed | Uses Firestore Storage |
| FR8: RSVP Functionality | High | ✅ Completed | RSVP button and Firestore logic implemented |
| FR9: Event Calendar | Medium | ✅ Completed | Added using FullCalendar on RSVP page only |
| FR10: Feedback and Rating System | Medium | 🔄 In Progress | Feedback button added, backend logic pending |
| FR11: Search Functionality | High | ✅ Completed | Implemented for events; vendor search works |
| FR12: Email Notifications | Medium | ✅ Completed | Requires Firebase Cloud Functions |
| FR13: Discussion Forum | Medium | ⏸ Postponed | Chat UI planned using Firebase Realtime DB |
| FR14: Mobile Responsiveness | Medium | ✅ Completed | Optimized later for deployment |
| FR15: Vendor Directory | Medium | ✅ Completed | Search + display of vendors with filters works |

---

## ⚙️ Technical & Non-Functional Tasks

| Task | Priority | Status | Notes |
|------|----------|--------|-------|
| NR1: Performance (Load < 3s) | High | ✅ Completed | Minify CSS/JS and compress media |
| NR2: Security (Auth, data storage) | High | ✅ Completed | Firebase handles encryption and auth |
| NR3: Usability | High | ✅ Completed | UI improvements and form validation |
| NR4: Reliability (99.9% uptime) | Medium | ✅ Completed | Firebase hosting supports this; needs monitoring |
| NR5: Scalability | Medium | ✅ Completed | Firebase handles scale |
| Unit Testing with Jest | High | 🔄 In Progress | Some tests written; more coverage needed |
| Firebase Cloud Functions Setup | Medium | 🔄 In Progress | Needed for email notifications |
| Pull Requests for Feature Branches | High | ✅ Adopted | Feature branches and PRs used for clean merges |
| Bug Tracking with GitHub Issues | High | ✅ In Use | Template created, issues actively tracked |

---

## 🧭 Notes & Next Steps

- Postponed features (Agenda, Calendar, Discussion Forum, Mobile) are excluded from MVP.
- Prioritize completing event editing, feedback submission logic, and email notifications next sprint.
- Improve unit test coverage across all user-facing functions.

