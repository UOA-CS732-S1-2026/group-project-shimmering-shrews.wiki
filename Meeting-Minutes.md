# Meeting Minutes

## Sprint Planning Meeting 1 — 26/03/2026

**Attendees:** Everyone

### Discussion
Initial sprint planning meeting to identify tasks and assign responsibilities for the first sprint.

### Tasks

| Task | Assigned | Definition of Done |
|------|----------|--------------------|
| Create a Sequence Diagram showing interactions between user, frontend, backend, and database | Alex | Diagram clearly shows interactions between User, Frontend, Backend, and Database. Focuses on MVP behavior |
| Create ERD for core domain entities and relationships required for the MVP | Romili | Core entities (User, Challenge, Challenge_Category, Challenge_Completion, Badge) with primary keys, foreign keys, and cardinality |
| Create low-fidelity wireframes in Figma for core user flows | Eric | Login/onboarding screen, user profile view, challenge list view, challenge detail view, map view |
| Initialize GitHub Project Board and Task Tracking | Romili / Each member creates their own tickets | Columns created: Product Backlog, Sprint Backlog, In Progress, In Review, Done |
| Integrate ORM library into the backend | Deferred to Sprint 2 | ORM connected to PostgreSQL, basic models for User generated and can perform CRUD operations |
| Initialize React (Vite) and TypeScript project structure | Michael | Project compiles, folder structure established for components/services |
| Initialize Node.js + Express server with TypeScript | Hafsa | Basic API routing set up, folder structure decided and created |
| Set up initial PostgreSQL database schema and seed data | Romili | Database created containing initial tables |

---

## Sprint Planning Meeting 2 — 02/04/2026

**Attendees:** Romili, Eric, Michael, Aditya, Alex

### Discussion
Reviewed Figma mockups, UML diagrams, and discussed what to start developing.

### Tasks

| Task | Assigned | Definition of Done |
|------|----------|--------------------|
| Display list view of user challenges | Alex | User stories 5 and 6 covered, tickets created for granular tasks |
| Work with Geoapify or OSM to display user challenges on a map (research task) | Eric | Figure out how to display map and data retrieved from database onto the map |
| Setup authentication with Google sign-in (US-1, US-2) | Romili | Google SSO with Supabase implemented |
| Add challenges and locations to database | Michael | Static data script run on database to populate tables |
| Integrate ORM library into the backend | Hafsa | ORM connected to PostgreSQL, basic models for User generated |
| User Profile Page after Login (US-03) | Aditya | Frontend layout complying with US-03 |
| Challenge detail view | Alex | View full challenge detail including location and XP, check-in toggle functionality with persisted state |

---

## Sprint Planning Meeting 3 — 17/04/2026

**Attendees:** Everyone

### Discussion
Discussed progress on the sprint. Goal for next sprint: complete the basic app flow — user logs in/signs up, views the challenge either on the map or list, and can mark a challenge as completed.

### Tasks

| Task | Assigned | Definition of Done |
|------|----------|--------------------|
| Implement check-in (US-12 and US-13) | - | When user clicks on a challenge, get their location. If within radius, check-in updates user_challenge to completed. Otherwise check-in is disabled |
| Show profile page details (US-3) | Aditya | Display user name, level, XP and streak from database using Controller/Service/DAO structure |
| Add API endpoint protection | Romili | Users can only access API endpoints their auth_id entitles them to |
| Populate user_challenge with challenges from challenge table | Alex | When user visits challenge view, check rows in user_challenge by user_id and current day. If 0, select challenges of various categories and copy to user_challenge |
| Handle permission denial (US-14 and US-15) | Hafsa | - |

---

## Sprint Planning Meeting 4 — 27/04/2026

**Attendees:** Everyone

### Discussion
- Discussed user challenge assignment within user radius and reassignment when user moves
- Added user story 10-B to show route to challenge location as a static line
- Discussed adding an accept button for challenges with route display on acceptance
- UX overhaul and animations discussed for more gamification

### Tasks

| Task | Assigned | Definition of Done |
|------|----------|--------------------|
| Implement check-in and XP awarded | Michael | - |
| Implement badge awarding | Romili | Badge progress/assignment trigger and badge awarded notification implemented |
| Level-up notification | Alex | - |
| Challenge assignment, refresh and reassignment | Hafsa | - |
| Bulk import challenge/location data from Geoapify Places API | Eric | - |
| Research deployment options | - | - |
| Implement streaks | Aditya | Streak calculated based on challenge completion by comparing present date with last completed challenge date |
| Create introductory/home page | Romili | - |
| Assign random usernames on signup | Aditya | Random exploration-themed usernames generated when user signs up |
| Show route to challenge location | Alex | - |
| Add accept button for challenges with route display | Hafsa | - |

---

## Sprint Planning Meeting 5 — 06/05/2026

**Attendees:** Romili, Hafsa, Michael, Aditya, Alex

### Discussion
- Reviewed progress from previous sprint
- Discussed remaining tasks before submission

### Tasks

| Task | Assigned | Definition of Done |
|------|----------|--------------------|
| Add badges to seed data | Romili | - |
| UI overhaul and animations | Michael | - |
| Deploy frontend (Vercel) | Eric | - |
| Deploy API server (Render) | Hafsa | - |
| Create test suite | - | - |
| UI tests | - | - |
| API testing | Hafsa | - |
| Level up and XP earned notification on challenge completion | Alex | - |
| Badge awarded notification | Alex | - |
| Leaderboard | Eric | - |
| README files with deployment instructions | Eric | - |
| Implement CI/CD pipeline | Hafsa | - |