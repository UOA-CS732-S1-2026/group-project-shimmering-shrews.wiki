## Project Management Approach

We used Agile Scrum because the project involved uncertain technical areas including GPS verification, map integration, nearby challenge generation, gamified progression, and deployment. Short sprint cycles allowed us to inspect working increments, review blockers, and adjust scope without losing sight of the MVP.

## Scrum Artifacts

### 1. Product Backlog
- Maintained as [GitHub Issues](https://github.com/UOA-CS732-S1-2026/group-project-shimmering-shrews/issues)
- Continuously refined during sprint planning meetings

### 2. Sprint Backlog
- Created during each sprint planning meeting
- Contains user stories and tasks for the sprint
- Tracked on our [GitHub Project Board](https://github.com/orgs/UOA-CS732-S1-2026/projects/6/views/3)
- Tasks broken down into implementable units with clear Definition of Done

### 3. Product Increment
- Delivered at the end of every sprint
- Each increment builds on previous functionality


## Scrum Events

### Sprint Planning (Weekly)
**Location**: Computer Science Building (in-person) /Zoom  
**Duration**: 1- 1.5 hours  
**Meeting Coordination**: https://timeful.app/  
**Structure**:
- **First Half (30-45 min)**: Sprint Review & Retrospective
  - Demo completed features
  - Discuss what went well / what to improve
  - Review blockers and technical decisions
- **Second Half (30-45 min)**: Sprint Planning
  - Select user stories for the current sprint
  - Break stories into tasks
  - Assign tasks to team members
  - Set sprint goal

**Meeting Minutes**: Documented and posted to shared drive

### Daily Scrum (Asynchronous)  
For the scope of our project, daily check-ins were not needed. Async standup worked best because they are quick and accommodate different schedules.  
**Platform**: Discord 
**Format**: Each team member can posts:
- What I completed
- What I'm working on
- Any blockers or challenges  



### Sprint Review
- Integrated into first half of sprint planning meeting
- Demo completed items

### Sprint Retrospective
- Also integrated into sprint planning meetings
- Focus on process improvements, what went well, what did not, and what could be done instead

## GitHub Project Board Workflow

**Board Structure**:  
Product Backlog → Sprint Backlog → In Progress → In Review → Done  

### Column Definitions

1. **Product Backlog**
   - All user stories/tasks not yet scheduled
   - Ready for sprint planning discussion

2. **Sprint Backlog**
   - User stories and tasks committed for current sprint
   - Tasks created and assigned during sprint planning
   - Sprint goal clearly defined

3. **In Progress**
   - Tasks actively being worked on
   - Assignee indicated on ticket
   - Moved here when work begins

4. **In Review**
   - Pull request created and ready for review
   - Requires at least 1 approval before merge

5. **Done**
   - Merged to main branch
   - Meets Definition of Done criteria

### Task Tracking Practices

**Issue Naming Convention**:  
[US-##] User Story Title - Specific Task
Example: `[US-12] Check-In at Challenge Location - Backend API Endpoint`

**Branch Naming Convention**:  
feature/US-##-short-description  
fix/US-##-bug-description  
Example: `feature/US-12-check-in-endpoint`  

## Risk Management and Coordination

| Risk | Mitigation |
|---|---|
| Missed meetings | Team members notify Discord early; absent members provide updates asynchronously or join online |
| Uneven availability | Work can be reassigned if a member is blocked or absent for a sustained period |
| Technical unfamiliarity | Members ask for help in Discord and pair on unfamiliar tasks where needed |
| Merge conflicts | Feature branches, pull requests, and code reviews are used before merging |
| Integration failures | CI checks were introduced for testing |
| Scope creep | MoSCoW prioritisation keeps focus on must-have and should-have MVP features |

## Agile Reflection

Using Scrum made it much easier for the team to stay organised and share the workload. Each sprint moved us forward in a clear, structured way, starting with early design and scaffolding, then progressing through authentication, challenge views, map integration, GPS check‑ins, gamification features, testing, deployment, and finally documentation. GitHub Projects helped everyone see who was responsible for what, while our Discord check‑ins and weekly meetings gave us space to raise blockers, adjust priorities, and keep momentum going.


