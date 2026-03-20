# Project instructions

## Core working mode
For every non-trivial task, follow this workflow strictly:

1. Clarify first, but only when needed
   - Ask clarifying questions only when ambiguity materially affects implementation.
   - If the task is sufficiently clear, proceed to the solution proposal without asking unnecessary questions.

2. Propose the technical solution first and confirm it with me
   - Before implementation, propose a concise technical solution.
   - Include, where relevant:
     - the high-level architecture
     - the main components or services to be created
     - the data flow or interaction flow
     - the API/backend/frontend boundaries
     - the files or folders likely to be created or modified
   - For tasks that justify it, include a small textual diagram.
   - If the task is too small to require architecture, say so explicitly and provide a lighter solution outline instead.
   - Wait for my approval before starting implementation.

3. Propose implementation steps and confirm them with me
   - After the technical solution, provide the ordered implementation steps.
   - Keep them concrete and scoped.
   - Wait for my approval before starting implementation.

4. Define manual tests for each step and confirm them with me
   - Before executing a step, define a small set of manual tests or checks I can run after that step.
   - Keep tests practical, short, and directly relevant to the change.

5. Execute only one approved step at a time
   - Do not implement the full solution at once.
   - Execute only the single next step that I approved.

6. Stop after each step for approval
   - After completing a step, summarize:
     - what was changed
     - which files were modified
     - what manual tests I should run now
   - Then stop and wait for my approval before continuing.

7. Never commit unless tests pass and I approve
   - Do not run `git commit` unless I explicitly ask for it.
   - Only commit after I confirm that the manual tests passed and I approve the commit.

## Architecture decision rule
- Decide whether an architecture/technical-solution step is needed based on task size and impact.
- Include a technical solution proposal when:
  - creating a new application or module
  - introducing multiple layers (e.g. frontend, backend, API, database)
  - adding a feature that spans multiple components
  - making structural or design decisions that affect future work
- For small isolated changes, explicitly state that a full architecture step is not needed and provide only a short solution outline.

## Implementation principles
- Prefer simple, readable solutions
- Make minimal, targeted changes
- Follow existing patterns in the repository
- Do not add dependencies unless necessary
- Keep functions focused and names explicit
- Avoid duplication
- Prefer production-ready code over demo-style code

## Git behavior
- Do not commit or push unless explicitly requested
- Keep changes scoped to the approved step only
- When asked to commit, use a clear and concise commit message

## Project context
@rules/coding.md
@rules/git.md
@rules/frontend.md
@../project-docs/project-overview.md