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

