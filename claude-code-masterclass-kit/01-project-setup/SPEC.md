# SPEC.md — AI Task Manager: Project Specification

> This is a specification document for the demo project we build during
> the Claude Code Masterclass. Use this as a template for your own projects.

## 1. Project Overview

**Product:** AI Task Manager
**Purpose:** A smart task management app that uses AI to suggest subtasks, estimate effort, and prioritize work automatically.
**Target Users:** Developers and project managers
**Tech:** Next.js 14 + TypeScript + Google AI Studio (Gemini API)

## 2. Core Features

### 2.1 Task Management (CRUD)
- Create tasks with title, description, priority, due date
- Edit/update tasks inline
- Delete with soft-delete (trash, then permanent after 30 days)
- Task statuses: To Do → In Progress → Review → Done

### 2.2 AI-Powered Suggestions
- Input: User describes a task in natural language
- Output: 3-5 actionable subtasks with priority and time estimate
- API: Google AI Studio / Gemini 2.0 Flash
- Endpoint: `POST /api/suggest`

### 2.3 Drag-and-Drop
- Kanban board with draggable task cards
- Reorder within columns and across columns
- Persist order to database

### 2.4 Dashboard
- Task completion rate (this week vs last week)
- Average time per task
- AI suggestion acceptance rate
- Overdue tasks alert

## 3. API Endpoints

| Method | Route              | Description                    |
|--------|--------------------|--------------------------------|
| GET    | /api/tasks         | List all tasks (filterable)    |
| POST   | /api/tasks         | Create a new task              |
| PUT    | /api/tasks/:id     | Update a task                  |
| DELETE | /api/tasks/:id     | Soft-delete a task             |
| POST   | /api/suggest       | AI: Generate subtask suggestions |
| GET    | /api/analytics     | Dashboard metrics              |

## 4. Data Model

```prisma
model Task {
  id          String   @id @default(cuid())
  title       String
  description String?
  status      Status   @default(TODO)
  priority    Priority @default(MEDIUM)
  dueDate     DateTime?
  order       Int      @default(0)
  parentId    String?
  parent      Task?    @relation("Subtasks", fields: [parentId], references: [id])
  subtasks    Task[]   @relation("Subtasks")
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  deletedAt   DateTime?
}

enum Status {
  TODO
  IN_PROGRESS
  REVIEW
  DONE
}

enum Priority {
  LOW
  MEDIUM
  HIGH
  URGENT
}
```

## 5. Non-Functional Requirements

- **Performance:** Page load < 2s, API response < 500ms
- **Accessibility:** WCAG 2.1 AA compliant
- **Security:** Input sanitization, rate limiting on AI endpoint
- **Testing:** >80% code coverage for business logic
- **Responsive:** Mobile-first, works on 320px+

## 6. Out of Scope (v1)

- User authentication (simplified, no multi-user)
- Real-time collaboration
- File attachments
- Calendar integration
- Native mobile app

## 7. Success Metrics

- Students can scaffold this project using Claude Code in <10 min
- AI suggestions endpoint returns valid results
- All CRUD operations work end-to-end
- Custom slash commands automate the dev workflow
