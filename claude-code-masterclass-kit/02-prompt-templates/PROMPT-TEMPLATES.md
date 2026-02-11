# Prompt Engineering Templates

> Use these templates during the Masterclass to teach prompt engineering.
> Each template demonstrates a specific technique with before/after examples.

---

## Template 1: The 4-Block Pattern (Anthropic's Recommended Structure)

```
INSTRUCTIONS:
[What Claude should do — clear, explicit actions]

CONTEXT:
[Background info — tech stack, constraints, domain knowledge]

TASK:
[The specific thing to accomplish right now]

OUTPUT FORMAT:
[Exactly how you want the response structured]
```

### Live Demo Example

```
INSTRUCTIONS:
Review the authentication module for security vulnerabilities.
Focus only on critical and high-severity issues.
Do not suggest style or formatting improvements.

CONTEXT:
We're building a healthcare app that must be HIPAA-compliant.
Stack: React 18 + Node.js + PostgreSQL via Prisma.
Auth uses NextAuth.js with JWT sessions.
The app stores patient health records.

TASK:
Audit src/server/auth/ directory for security risks.

OUTPUT FORMAT:
Table with columns: Severity | File:Line | Vulnerability | Fix
Followed by a 2-sentence summary.
```

---

## Template 2: XML Tags Structure

```xml
<role>
You are a [specific role] with expertise in [domain].
</role>

<context>
[Project background, tech stack, constraints, domain info]
</context>

<instructions>
[Step-by-step what to do]
</instructions>

<examples>
<example>
Input: [sample input]
Output: [desired output]
</example>
<example>
Input: [sample input]
Output: [desired output]
</example>
</examples>

<output_format>
[How to structure the response]
</output_format>
```

### Live Demo Example

```xml
<role>
You are a senior React developer specializing in performance optimization.
</role>

<context>
Our dashboard component renders 500+ items and has become sluggish.
We use React 18 with TypeScript. State management via Zustand.
Users report 2-3 second delays when switching tabs.
</context>

<instructions>
1. Analyze the TaskList component for performance issues
2. Identify unnecessary re-renders
3. Suggest memoization strategies
4. Provide refactored code
</instructions>

<examples>
<example>
Issue: Component re-renders on every parent state change
Fix: Wrap in React.memo() with custom comparison function
</example>
</examples>

<output_format>
For each issue:
- **Problem**: What's causing the performance hit
- **Impact**: How much it affects render time
- **Solution**: Code snippet with the fix
</output_format>
```

---

## Template 3: Few-Shot Prompting

```
I need you to [task description]. Here are examples of the
exact style and format I want:

<example>
Input: [sample]
Output: [desired result]
</example>

<example>
Input: [sample]
Output: [desired result]
</example>

<example>
Input: [sample — include an edge case]
Output: [desired result for edge case]
</example>

Now process this:
Input: [actual input]
```

### Live Demo Example

```
Generate commit messages following our project conventions:

<example>
Input: Added login form with email and password fields plus validation
Output: feat(auth): add login form with email/password validation
</example>

<example>
Input: Fixed the bug where large image uploads crash the server
Output: fix(upload): prevent server crash on large image uploads
</example>

<example>
Input: Updated README with new API documentation
Output: docs(readme): add API endpoint documentation
</example>

Now generate a commit message for:
Input: Added drag and drop functionality to the task board so users can reorder tasks
```

---

## Template 4: Chain-of-Thought / Think Step-by-Step

```
Before providing your answer, think through this step-by-step:

1. [First thing to analyze]
2. [Second consideration]
3. [Third evaluation]
4. [Final recommendation with reasoning]

Show your reasoning for each step before giving the final answer.
```

### Live Demo Example (Claude Code)

```
think: Analyze our API's performance issues step by step.

1. First, read the API route files in src/server/api/
2. For each endpoint, check if database queries are optimized
3. Look for N+1 query patterns
4. Check if we're missing database indexes
5. Identify any synchronous operations that should be async
6. Rank the top 3 bottlenecks by estimated impact
7. Provide a fix for each with before/after code
```

---

## Template 5: Role + Motivation (Why It Matters)

```
You are a [specific expert role].

[TASK]: [What to do]

[WHY THIS MATTERS]: [Explain the real-world consequence]
This context helps you prioritize correctly.

[CONSTRAINTS]:
- [Rule 1 + reason it exists]
- [Rule 2 + reason it exists]
- [Rule 3 + reason it exists]
```

### Live Demo Example

```
You are a database architect with 15 years of experience
designing schemas for high-traffic applications.

TASK: Design the database schema for our task management app.

WHY THIS MATTERS: We expect 100K users in the first year.
Poor schema design now means expensive migrations later.
Every query must be fast because users interact with tasks
hundreds of times per day.

CONSTRAINTS:
- Use PostgreSQL (our infra team already manages it)
- Support soft deletes (legal requires 90-day data retention)
- Must handle hierarchical tasks (subtasks of subtasks)
  because our AI generates nested subtask structures
- Optimize for reads over writes (80/20 ratio)
```

---

## Template 6: Negative Examples (Defining Boundaries)

```
[Task description]

DO this:
- [Desired behavior 1]
- [Desired behavior 2]

DO NOT do this:
- [Undesired behavior 1 + why]
- [Undesired behavior 2 + why]

<good_example>
[Example of correct output]
</good_example>

<bad_example>
[Example of what NOT to produce + why it's wrong]
</bad_example>
```

### Live Demo Example

```
Write error messages for our API responses.

DO this:
- Be specific about what went wrong
- Suggest what the user can do to fix it
- Use consistent JSON structure

DO NOT do this:
- Never expose stack traces (security risk)
- Never say "something went wrong" (too vague for debugging)
- Never include database column names (leaks schema info)

<good_example>
{
  "error": "Task title is required and must be 1-200 characters.",
  "code": "VALIDATION_ERROR",
  "field": "title"
}
</good_example>

<bad_example>
{
  "error": "Error: column 'title' cannot be null in tasks table",
  "stack": "at TaskService.create (src/services/task.ts:45:12)..."
}
This is bad because it exposes database schema and internal paths.
</bad_example>
```
