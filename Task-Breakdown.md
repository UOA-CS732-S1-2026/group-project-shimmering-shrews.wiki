Kanban Board was used to assign and track tasks: https://github.com/orgs/UOA-CS732-S1-2026/projects/6/views/3

## Tasks Identified & Assigned
### Sprint 1

| Category | Task | Assigned To | Definition of Done |
|----------|------|-------------|-------------------|
| **Design Artifact - UML** | Create a Sequence Diagram showing interactions between User, Frontend, Backend, and Database. Focus on MVP behavior only. | Alex | Diagram clearly shows interactions between User, Frontend, Backend, and Database. Focuses on MVP behavior. |
| **Design Artifact - ERD** | Create diagram for core domain entities and relationships required for the MVP. | Romili | Core entities documented (User, Challenge, Challenge_Category, Challenge_Completion, Badge). Primary keys, foreign keys, and cardinality between entities clearly shown. |
| **Design Artifact - UI Wireframe** | Create low-fidelity wireframes in Figma for core user flows. | Eric/Aditya | Wireframes complete for: Login/onboarding screen, User profile view, Challenge list view, Challenge detail view, Map view (optional). |
| **Project Board Setup** | Initialize GitHub Project Board with columns and add initial tickets. | Romili / Each member creates their own tickets | Columns created: Product Backlog, Sprint Backlog, In Progress, In Review, Done. Tickets for Design, Infrastructure, and User Stories added. |
| **Infrastructure - Frontend Scaffolding** | Initialize React (Vite) + TypeScript project structure. | Michael | Project compiles successfully. Folder structure established for components/services. Initial routing setup. |
| **Infrastructure - Backend Scaffolding** | Initialize Node.js + Express server with TypeScript. | Hafsa | Basic API routing set up. Folder structure decided and created (controllers, services, routes). Server runs and responds to health check endpoint. |
| **Infrastructure - Database Setup** | Set up initial PostgreSQL database schema based on ERD and populate with minimal seed data. |Hafsa| Database created on Supabase. Initial tables created (User, Challenge, Challenge_Category minimum). Connection from backend verified. |
| **Infrastructure - ORM** | Integrate an Object-Relational Mapping (ORM) library into backend to manage database access. | **DEFERRED TO SPRINT 2** | ORM connected to PostgreSQL. Basic models for User generated. Can perform CRUD operations. |


### Sprint 2

| Category | Task | Assigned To | Definition of Done |
|----------|------|-------------|-------------------|
| **Frontend** | Display list view of user challenges (US-5, US-6) | Alex | Challenges displayed with title, category, distance, XP. Category colors/icons implemented. Responsive design. |
| **Mapping** | Research task: Display challenges on map using Geoapify or OSM (relates to US-10) | Eric | Research complete: documented how to display map, how to show markers from database data. Demo prototype working locally. |
| **Authentication** | Setup authentication with Google Sign-In (US-1, US-2) | Romili | Google SSO integrated via Supabase. Users can register and login. Auth state persists. Redirects work correctly. |
| **Backend** | Add challenges and locations to database | Michael | Static data script created and executed. Database contains challenges across multiple categories and locations. |
| **Infrastructure - ORM** | Integrate Prisma ORM into backend (carried from Sprint 1) | Hafsa | Prisma connected to PostgreSQL. Schema defined for User model. Can perform CRUD operations (create, read, update, delete users).  Seed script documented. |
| **Frontend** | User Profile Page after login (US-3) | Aditya | Profile page displays: user name, level, XP, streak. Data fetched from backend API. Responsive layout. |
| **Frontend + API** | Challenge Detail View (US-7) | Alex | Full challenge detail page implemented. Shows: description, location, XP, Check-in button. Check-in toggle functionality with persisted state. |

### Sprint 3


| Category | Task | Assigned To | Definition of Done |
|----------|------|-------------|-------------------|
| **Backend + Frontend** | Implement check-in (US-12, US-13) | Michael | When user clicks Check-in button: get user's current GPS location. If within 50m radius, mark challenge as completed in user_challenge table. Otherwise, show error message with distance. XP awarded on success. |
| **Backend** | Show profile page details (US-3) | Aditya | GET endpoint `/api/users/:id/profile` returns: username, level, XP, streak. Uses Controller/Service/DAO structure. Endpoint tested and working. |
| **Backend** | Add API endpoint protection | Romili | Users can only access API endpoints their auth_id entitles them to (e.g., viewing their own profile, not others'). Middleware implemented to verify JWT and user ownership. |
| **Backend** | Populate user_challenge table with daily challenges | Alex | When user visits challenges view: check rows in user_challenge for their user_id + current day. If 0, select 3 challenges of varying categories near user's location and insert into user_challenge. Algorithm documented. |
| **Frontend** | Handle location permission denial (US-14, US-15) | Hafsa | If user denies location permission: show explanatory banner, disable Check-in button with tooltip explaining why GPS is needed. Graceful UX. |
| **Frontend** | Map View | Eric |Implement map view to show challenges displayed on the list as pins on the map |
| **Infrastructure** | Decide on location representation: geography vs lat/long | Team Decision | Review if PostGIS geography type is needed or if lat/long columns are sufficient. Document decision and rationale. |

### Sprint 4

| Category | Task | Assigned To | Definition of Done |
|----------|------|-------------|-------------------|
| **Backend + Frontend** | Implement check-in + XP awarded notification | Michael | On successful check-in: XP added to user total, animated "+50 XP" notification shown, user profile immediately reflects new XP. |
| **Backend** | Implement badge awarding system | Romili | Badge progress/assignment trigger implemented. When user meets badge criteria: badge added to user_badges table, notification shown. Examples: "First Check-in", "5 Food Challenges", "7-Day Streak". |
| **Frontend** | Level-up notification | Alex | When XP crosses level threshold: celebration modal shown with confetti animation, displays new level, "Continue" button to dismiss. |
| **Backend** | Challenge assignment, refresh, and reassignment logic | Eric | If user has o active challenges: fetch new challenges within radius.. Reassignment if user moves to new area. |
| **Backend** | Bulk import challenge/location data from Geoapify Places API | Eric | Script created to import places from Geoapify (restaurants, parks, museums). At least 50 new challenges added to database across categories. |
| **Research** | Research deployment options (cheap/simple) | Romili/Eric | Document 2-3 deployment options for frontend and backend with pricing, ease of setup. Recommendation made for Sprint 5 deployment. |
| **Backend** | Implement streaks calculation | Aditya | Streak calculated based on challenge completion. Compare current date with user's last completed challenge date. If >1 day gap: streak resets. Display on profile. |
| **Frontend** | Create introductory/home page | Romili | Landing page for new users explaining app concept. "Get Started" CTA button. Clean, inviting design. |
| **Backend** | Assign random usernames on signup | Aditya | When user signs up via Google: generate random exploration-themed username (e.g., "WanderingExplorer42"). Store in display_name field. |
| **Frontend + Backend** | Directions: show route to challenge location | Hafsa | When user accepts challenge: fetch route from user location to challenge using Geoapify Routing API. Display as polyline on map. |
| **Frontend + Backend** | Challenge acceptance flow with tracking | Hafsa | "Accept Challenge" button on detail view. On click: set accepted_at timestamp, show route, display "On Your Way" animation. If not completed in 24h: mark as cancelled. |

### Sprint 5

| Category | Task | Assigned To | Definition of Done |
|----------|------|-------------|-------------------|
| **Frontend** | UI Overhaul: consistent design, animations, gamified feel | Michael | Color scheme applied consistently. Smooth transitions between screens. Loading spinners. Error states handled gracefully. "Gamified" visual style. |
| **Backend** | Implement Streaks (final polish if needed) | Aditya | Streak calculation verified correct across edge cases. Display on profile accurate. |
| **Backend** | Create badges and add to seed data | Romili | At least 8 badges defined in seed file with icons. Badge icons designed or sourced. All badges have clear criteria. |
| **Backend** | Add more challenges around everyone's location for testing | Romili | Seed data includes challenges near each team member's location (for testing purposes). |
| **Design** | Badge icons design/sourcing | Romili | Icons for all 8 badges. Consistent style. Uploaded to repo. |
| **Deployment** | Deploy Frontend to Vercel | Eric | Frontend deployed and accessible via public URL. Environment variables configured. CORS properly set up. |
| **Deployment** | Deploy API server to Render | Romili | Backend deployed and accessible. Database connection working. Health check endpoint responds. |
| **Testing** | Create Test Suite (backend unit + integration tests) | Hafsa | Test suite created using Jest. Coverage for critical paths: auth, check-in, badge awarding, XP calculation. Tests passing in CI. |
| **Testing** | UI Tests (frontend component tests) | Alex | Component tests for key UI components. React Testing Library setup. Tests for challenge list, profile, check-in flow. |
| **Testing** | API testing (endpoint tests) | Hafsa | API endpoint tests using Supertest. All CRUD operations tested. Auth middleware tested. Error cases covered. |
| **Testing** | Database tests | Hafsa | Database query tests. Test seed data script. Verify constraints and relationships. |
| **Testing** | Integration tests (end-to-end) | Hafsa | E2E tests for critical user flows: signup → view challenges → check-in → view profile. Uses Playwright or Cypress. |
| **Frontend** | Level-up and XP earned notification on challenge completion | Alex | Notification shows: "+50 XP" and/or "Level Up to Level 3!" Combined into single notification experience. Smooth animation. |
| **Frontend** | Badge awarded notification | Alex | When badge earned: notification modal with badge icon, name, description. "Awesome!" button to dismiss. |
| **Frontend** | Leaderboard page (US-31) | Eric | Leaderboard showing top 10 users by XP. User's own rank always visible. Updates when user completes challenges. |
| **Documentation** | README files: frontend, backend, root | Eric | Three README files created. Root README: project overview, tech stack, setup instructions, team. Frontend README: setup, folder structure, key features. Backend README: API routes, setup, database schema. |
| **Documentation** | Complete deployment instructions | Eric | Step-by-step deployment guide in README. Environment variables documented. Database setup instructions. |
| **Documentation** | Upload minutes of meeting to GitHub | Eric/Hafsa | All 5 sprint planning meeting minutes uploaded to wiki. Formatted clearly. Linked from wiki home. |
| **DevOps** | Implement CI/CD pipeline | Hafsa | GitHub Actions workflow created. Runs on every PR: linting, type checking, tests. Deploys to staging on merge to main. Badge on README showing build status. |

