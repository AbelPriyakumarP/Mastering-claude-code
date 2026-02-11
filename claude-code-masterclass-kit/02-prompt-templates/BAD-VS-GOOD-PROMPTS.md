# Bad Prompt vs Good Prompt — Live Demo Comparisons

> INSTRUCTOR: Run each pair in Claude Code side-by-side.
> Let the audience SEE the difference in output quality.

---

## Pair 1: Vague vs Specific

### ❌ BAD PROMPT
```
Review my code and make it better.
```

### ✅ GOOD PROMPT
```
Review src/server/api/tasks.ts for:
1. SQL injection vulnerabilities
2. Missing input validation
3. Unhandled error cases

Output as a table: Severity | Line | Issue | Fix
Only report actual problems, not style suggestions.
```

**What to tell the audience:** "Notice how the bad prompt gives Claude no direction. It might refactor, rename variables, add comments, or do something completely different each time. The good prompt gets the SAME quality result every time."

---

## Pair 2: No Context vs Rich Context

### ❌ BAD PROMPT
```
Help me with my API.
```

### ✅ GOOD PROMPT
```
<context>
I'm building a REST API for a task management app.
Stack: Node.js + Express + Prisma + PostgreSQL.
The /api/tasks endpoint currently returns all tasks
with no pagination, and it's slow for users with 500+ tasks.
</context>

<task>
Add cursor-based pagination to GET /api/tasks.
Return 20 items per page with a nextCursor field.
</task>

<output_format>
1. Modified route code
2. Updated Prisma query
3. Example API response shape
</output_format>
```

**What to tell the audience:** "The first prompt is like calling a plumber and saying 'fix my house.' The second is like saying 'the kitchen sink is leaking at the pipe junction under the cabinet, here's a photo.'"

---

## Pair 3: No Examples vs Few-Shot

### ❌ BAD PROMPT
```
Write test descriptions for my functions.
```

### ✅ GOOD PROMPT
```
Write test descriptions for functions in src/lib/utils.ts.

Follow this exact naming convention:

<example>
Function: calculateTotal(items)
Tests:
- "should return 0 for empty array"
- "should sum prices correctly for multiple items"
- "should handle negative prices (refunds)"
- "should throw TypeError for non-array input"
</example>

<example>
Function: formatDate(date)
Tests:
- "should format ISO date to 'MMM DD, YYYY'"
- "should return 'Invalid Date' for null input"
- "should handle timezone differences correctly"
</example>

Now write tests for all functions in the file.
```

**What to tell the audience:** "Few-shot examples are like showing a new employee samples of previous work. Without them, they guess. With them, they match your standards exactly."

---

## Pair 4: No Role vs Defined Role

### ❌ BAD PROMPT
```
Check my code for problems.
```

### ✅ GOOD PROMPT
```
You are a penetration testing specialist conducting a
formal security audit for a healthcare application
that stores patient records.

Approach this code with the mindset of an attacker
trying to extract data or gain unauthorized access.

Scan src/server/ for:
- Authentication bypass opportunities
- Data exposure through API responses
- Privilege escalation vectors

Rate each finding: Critical / High / Medium / Low
Include proof-of-concept attack for Critical findings.
```

**What to tell the audience:** "The role doesn't just change Claude's tone — it changes what Claude LOOKS FOR. A 'security auditor' looks for different things than a 'code reviewer' or a 'performance engineer.'"

---

## Pair 5: No Format vs Explicit Format

### ❌ BAD PROMPT
```
Explain how our auth system works.
```

### ✅ GOOD PROMPT
```
Explain how our authentication system works.

Structure your response as:

## Architecture Overview
[2-3 sentences, high-level flow]

## Authentication Flow
[Numbered steps from login to session creation]

## Token Lifecycle
[How JWTs are created, validated, refreshed, expired]

## Security Measures
[List each security feature and why it exists]

Keep each section under 100 words. Use code snippets
only when showing actual function signatures.
Do NOT use bullet points — write in prose paragraphs.
```

**What to tell the audience:** "If you don't specify the format, Claude will choose for you — and it might not be what you wanted. Specifying format is free and saves you from reformatting later."
