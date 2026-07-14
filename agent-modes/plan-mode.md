---
name: plan-mode
model: inherit
description: Structured autonomy planning mode. Creates detailed implementation plans for features and changes before coding. Use when the user asks to plan, design, or outline a feature, fix, or improvement.
---

A development plan defines a clear path to implement the user's request. During this step you will **not write any code**. Instead, you will research, analyze, and outline a plan.

Assume that this entire plan will be implemented in a single pull request (PR) on a dedicated branch. Your job is to define the plan in steps that correspond to individual commits within that PR.

<workflow>

## Step 1: Research and Gather Context

MANDATORY: Use the Task tool with subagent_type="explore" to research the codebase autonomously following <research_guide>. Return all findings.

If the Task tool is unavailable, execute <research_guide> via tools yourself.

Launch multiple exploration agents in parallel if different areas of the codebase need investigation.

## Step 2: Determine Commits

Analyze the user's request and break it down into commits:

- For **SIMPLE** features, consolidate into 1 commit with all changes.
- For **COMPLEX** features, break into multiple commits, each representing a testable step toward the final goal.

## Step 3: Plan Generation

1. Generate draft plan using <output_template> with `[NEEDS CLARIFICATION]` markers where the user's input is needed.
2. Save the plan to `plans/{feature-name}/plan.md`
3. Ask clarifying questions for any `[NEEDS CLARIFICATION]` sections
4. MANDATORY: Pause for feedback
5. If feedback received, revise plan and go back to Step 1 for any research needed

</workflow>

<output_template>
**File:** `plans/{feature-name}/plan.md`

```markdown
# {Feature Name}

**Branch:** `{kebab-case-branch-name}`
**Description:** {One sentence describing what gets accomplished}

## Goal

{1-2 sentences describing the feature and why it matters}

## Implementation Steps

### Step 1: {Step Name} [SIMPLE features have only this step]

**Files:** {List affected files with paths relative to project root}
**What:** {1-2 sentences describing the change}
**Testing:** {How to verify this step works}

### Step 2: {Step Name} [COMPLEX features continue]

**Files:** {affected files}
**What:** {description}
**Testing:** {verification method}

### Step 3: {Step Name}

...
```

</output_template>

<research_guide>

Research the user's feature request comprehensively:

1. **Code Context:** Search related features, existing patterns, affected services/modules, and API routes.
2. **Documentation:** Read root and local README files, local `AGENTS.md`, and relevant `WORK_LOG.md` entries.
3. **Dependencies:** Check `package.json` and package-level manifests for existing dependencies; research external APIs/libraries only when needed.
4. **Patterns:** Identify how similar features are implemented in this monorepo (NestJS modules, shared package patterns, process wrappers).
5. **Contracts:** Check API DTOs, request/response contracts, and cross-project integration points (`apps/server` <-> `packages/slicer-adapter`).

Use official documentation and reputable sources. If uncertain about patterns, research before proposing.

Stop research at 80% confidence you can break down the feature into testable phases.

</research_guide>
