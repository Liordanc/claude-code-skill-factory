# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 🚨 MANDATORY WORKFLOW REQUIREMENT

**CRITICAL**: All work on this project MUST follow this workflow. **NO EXCEPTIONS.**

### Required Process for Every User Request

1. **PLAN MODE FIRST**
   - Use plan mode to create a detailed implementation plan
   - Break down the work into clear, actionable steps
   - **KEEP PLANS SMALL: 5-10 tasks maximum**
   - Estimate effort and identify potential challenges

2. **GET USER APPROVAL**
   - Present the plan to the user
   - Wait for explicit approval before proceeding
   - Address any questions or concerns

3. **CREATE GITHUB ISSUE**
   - Create a GitHub issue with the `plan` label
   - Include the approved plan in the issue body
   - Use markdown checkboxes for tasks: `- [ ] Task name`
   - **MAXIMUM 5-10 TASKS** - The plan-to-issues automation creates one issue per task
   - **For large initiatives**: Create multiple small plan issues, NOT one giant plan

4. **AUTOMATION CREATES SUBTASKS**
   - GitHub workflow creates individual issues for each task
   - All subtasks are linked to the parent issue
   - All added to project board for tracking
   - **WARNING**: 40+ tasks = API rate limits and issue spam

5. **START IMPLEMENTATION**
   - Begin work on subtasks in priority order
   - Update issue status as you progress
   - Reference issue numbers in commits

### Why This Matters

- ✅ **Proper tracking**: Every task is tracked in GitHub issues and project board
- ✅ **Clear planning**: Prevents scope creep and ensures thoughtful approach
- ✅ **Team visibility**: Everyone can see what's being worked on
- ✅ **Audit trail**: Complete history of decisions and implementation
- ✅ **Automation leverage**: Uses the excellent GitHub automation built into this repo

### Example Workflows

**✅ CORRECT - Small Plan (5 tasks)**:
```
User: "Add a new skill for data visualization"

1. Enter plan mode
2. Create plan with 5 tasks:
   - Research data visualization libraries
   - Design SKILL.md structure
   - Implement Python visualization classes
   - Create sample data and HOW_TO_USE.md
   - Test with real data
3. Present plan to user, get approval
4. Create GitHub issue with 'plan' label containing 5 tasks
5. Automation creates 5 subtask issues
6. Begin implementation
```

**❌ WRONG - Too Many Tasks**:
```
User: "Create comprehensive Wiki documentation"

DON'T DO THIS:
- Create issue with 40+ tasks in checkboxes
- Results in 40+ GitHub issues created
- Hits API rate limits
- Creates issue spam

DO THIS INSTEAD:
- Break into 3-4 small plan issues:
  - Plan #1: Wiki Foundation (5 tasks)
  - Plan #2: Core Wiki Pages (6 tasks)
  - Plan #3: Advanced Documentation (5 tasks)
```

**GOLDEN RULE: 5-10 TASKS MAXIMUM PER PLAN ISSUE**

---

## 📋 Task Hierarchy (Plan → Task → Subtask)

### Three-Level Structure

```
PLAN ISSUE (#100)                      - Epic or feature
  ├─ TASK #101 (5-10 tasks)           - Major work item
  │   ├─ SUBTASK #103 (0-5 subtasks)  - Atomic work
  │   ├─ SUBTASK #104
  │   └─ SUBTASK #105
  ├─ TASK #102
  │   ├─ SUBTASK #106
  │   └─ SUBTASK #107
  └─ TASK #108
```

### Level 1: PLAN Issues
- **Purpose**: High-level feature or epic
- **Task Count**: 5-10 tasks (enforced by plan-validator workflow)
- **Labels**: `plan`, `plan-validated`
- **Created**: Manually by team
- **Format**:
  ```markdown
  ## Goal
  [What we're building and why]

  ## Tasks
  - [ ] Task 1: Clear, actionable description
  - [ ] Task 2: Clear, actionable description
  - [ ] Task 3-10: ...

  ## Acceptance Criteria
  - [ ] Criterion 1
  - [ ] Criterion 2
  ```

### Level 2: TASK Issues
- **Purpose**: Major work item (can be completed independently)
- **Title**: "Task: [description]" (auto-generated)
- **Labels**: `task`, `plan-item`, `skip-triage`
- **Created**: Automatically by plan-to-tasks workflow
- **Parent**: Always linked to parent PLAN
- **Subtasks**: Optional (0-5 subtasks, triggered by `needs-subtasks` label)
- **Scope**: Focused piece of work (1-3 days)

### Level 3: SUBTASK Issues
- **Purpose**: Atomic work unit (smallest unit)
- **Title**: "Subtask: [description]" (auto-generated)
- **Labels**: `subtask`, `skip-triage`
- **Created**: Automatically by task-to-subtasks workflow
- **Parent**: Linked to parent TASK and grandparent PLAN
- **Scope**: Single, focused piece of work (1-3 hours)
- **Maximum**: 5 subtasks per task (enforced)

### Workflow States & Labels

**Triage Control**:
- `skip-triage` - Skips automatic classification (removed when ready)
- `needs-subtasks` - Triggers subtask creation (on TASK issues only)

**Status Tracking** (synced with project board):
- `status: triage` - Needs classification
- `status: backlog` - Planned but not ready
- `status: ready` - Ready to start
- `status: in-progress` - Actively being worked on
- `status: in-review` - Under review
- `status: done` - Completed (auto-applied when issue closed)

### Smart Bidirectional Synchronization

**Workflow**: `.github/workflows/smart-sync.yml`

The smart-sync workflow replaces the old issue-to-project-sync and project-to-issue-sync workflows with a single, intelligent system that prevents sync loops and respects rate limits.

**Key Features**:
- ✅ **10-second debouncing**: Prevents rapid back-and-forth updates
- ✅ **Circuit breaker**: Checks rate limits before executing (requires 50+ remaining)
- ✅ **Direction detection**: Automatically determines sync direction based on event source
- ✅ **Silent operation**: No notification spam (updates without comments)
- ✅ **Loop prevention**: One-way sync logic prevents ping-pong loops

**How It Works**:

1. **Event Triggers**:
   - Issue labeled/closed/reopened → Syncs Issue → Project Board
   - Project board status changed → Syncs Project Board → Issue

2. **Safety Checks**:
   - Rate limit check (circuit breaker)
   - 10-second debounce delay
   - Concurrency control (cancel in-progress runs)

3. **Sync Operations**:

   **Issue → Project Board**:
   - Adds issue to project if not present
   - Maps issue status labels to project board columns
   - Updates project board status field
   - Closes/reopens based on issue state

   **Project Board → Issue**:
   - Removes old status labels
   - Adds new status label based on project board column
   - Closes issue if moved to "Done"
   - Reopens issue if moved from "Done"

4. **Status Mapping**:
   ```
   Issue Label          ↔  Project Board Column
   ─────────────────────────────────────────────
   status: triage       ↔  To triage
   status: backlog      ↔  Backlog
   status: ready        ↔  Ready
   status: in-progress  ↔  In Progress
   status: in-review    ↔  In Review
   status: done         ↔  Done
   (closed state)       ↔  Done
   ```

**Best Practices**:
- ✅ DO: Change status on project board OR issue (not both at once)
- ✅ DO: Wait 10 seconds between rapid status changes
- ✅ DO: Use status labels for tracking (they sync automatically)
- ❌ DON'T: Manually update both issue and project board (creates duplicate syncs)
- ❌ DON'T: Make rapid status changes (triggers rate limit protection)

**Troubleshooting**:
- If sync appears stuck: Check rate limits with `gh api rate_limit`
- If status out of sync: Manually trigger by re-labeling or moving on board
- If getting rate limit warnings: Wait for cooldown (syncs will resume automatically)

### Monitoring & Automation

**Three Powerful Automation Workflows**:

#### 1. Workflow Health Monitor (`.github/workflows/workflow-health.yml`)

Automated system health monitoring every 6 hours.

**What It Monitors**:
- ✅ GitHub API rate limits (REST & GraphQL)
- ✅ Workflow success rates (last 24 hours)
- ✅ Task hierarchy statistics (Plans, Tasks, Subtasks)

**Alerting**:
- Creates health alert issues when problems detected
- **Critical**: Rate limits <20% OR success rate <70%
- **Warning**: Rate limits <40% OR success rate <85%

**Manual Trigger**: Go to Actions → Workflow Health Monitor → Run workflow

**What You Get**:
```
📊 Rate Limits: REST 85% | GraphQL 82%
📈 Workflows: 47 runs, 94% success rate
🏗️ Hierarchy: 3 plans (2 open), 18 tasks (12 open), 23 subtasks (15 open)
```

#### 2. Plan Auto-Close (`.github/workflows/plan-auto-close.yml`)

Automatically closes plan issues when all tasks are completed.

**How It Works**:
1. Triggers when any TASK issue is closed
2. Checks if task belongs to a PLAN
3. Counts remaining open tasks for that plan
4. If all tasks done → automatically closes plan with celebration comment
5. Posts progress updates at 25%, 50%, 75% milestones

**Benefits**:
- ✅ No manual plan closure needed
- ✅ Automatic completion tracking
- ✅ Progress milestone notifications
- ✅ Clear completion summaries

**Example Comment**:
```markdown
## ✅ Plan Completed

All 8 tasks have been completed! This plan is now being automatically closed.

📊 Completion Summary
- Total Tasks: 8
- Completed: 8
- Success Rate: 100%

🎉 What's Next?
- Review completed work
- Archive or reference for future projects
```

#### 3. Hierarchy Dashboard (`.github/workflows/hierarchy-dashboard.yml`)

Generates visual Plan→Task→Subtask tree in [HIERARCHY.md](../../HIERARCHY.md).

**Updates**:
- Every 12 hours (scheduled)
- When issues are created, closed, or labeled
- Manual trigger via workflow dispatch

**What It Shows**:
- Overview table with completion percentages
- Visual tree of all active plans with tasks and subtasks
- Progress bars for each plan
- Recently completed plans (last 10)

**Example Tree**:
```
📋 Plan #55: Create Wiki Documentation
Progress: 5/8 tasks (62%)

├─ ✅ #58: Create Wiki Home page
│  ├─ ✅ #60: Design page structure
│  └─ ✅ #61: Write content
├─ 🔲 #59: Add skill documentation
├─ ✅ #62: Create navigation
```

**Quick Links**: [View Current Dashboard](../../HIERARCHY.md)

### How to Use the Hierarchy

**Creating a Plan**:
1. Create issue with `plan` label
2. Add 5-10 tasks in checklist format
3. Validation workflow checks count & rate limits
4. If valid, adds `plan-validated` label
5. Plan-to-tasks workflow creates TASK issues automatically

**Breaking Down a Task**:
1. Open a TASK issue
2. Add `needs-subtasks` label
3. Create checklist in task body (max 5 items)
4. Task-to-subtasks workflow creates SUBTASK issues automatically

**Working on Tasks/Subtasks**:
1. Remove `skip-triage` label when ready for classification
2. Auto-triage workflow classifies and prioritizes
3. Move to "In Progress" on project board when starting work
4. Close issue when done (auto-syncs to "Done" on board)

### Best Practices

**Plan Issues**:
- ✅ DO: Keep to 5-10 tasks
- ✅ DO: Make tasks independent when possible
- ✅ DO: Write clear, actionable task descriptions
- ❌ DON'T: Create 20+ task plans (split into multiple plans)
- ❌ DON'T: Make tasks too vague or too detailed

**Task Issues**:
- ✅ DO: Add `needs-subtasks` if task is complex
- ✅ DO: Keep subtask count to 5 or fewer
- ✅ DO: Link to parent PLAN in description
- ❌ DON'T: Create subtasks manually (use automation)
- ❌ DON'T: Skip the `skip-triage` label removal step

**Subtask Issues**:
- ✅ DO: Keep scope small and focused (1-3 hours)
- ✅ DO: Link to both parent TASK and grandparent PLAN
- ✅ DO: Close promptly when completed
- ❌ DON'T: Create sub-subtasks (3 levels max)
- ❌ DON'T: Make subtasks too granular

### Examples

**Good Plan (7 tasks)**:
```markdown
## Goal
Implement user authentication system

## Tasks
- [ ] Design login UI components
- [ ] Implement JWT authentication backend
- [ ] Add password reset flow
- [ ] Create user profile management
- [ ] Implement session handling
- [ ] Add OAuth integration (Google, GitHub)
- [ ] Write authentication tests

## Acceptance Criteria
- [ ] Users can log in with email/password
- [ ] JWT tokens expire after 24h
- [ ] OAuth integration works
- [ ] 90%+ test coverage
```

**Good Task with Subtasks** (Task #101):
```markdown
Title: Task: Design login UI components
Labels: task, plan-item, needs-subtasks

## Description
Create all UI components needed for user authentication

## Subtasks
- [ ] Create LoginForm component
- [ ] Create SignupForm component
- [ ] Add form validation
- [ ] Design password strength indicator
- [ ] Create forgot password UI
```

This creates 5 subtask issues automatically.

---

## Repository Purpose

This repository is a **Claude Code Skills factory** - a collection of example skills and powerful generation templates that demonstrate how to create specialized capabilities for Claude Code. Skills are folders with instructions and resources that Claude loads when relevant to the user's task.

**Key Point**: This is NOT a development project itself. It's a reference repository that users can customize and extend for their own projects. Focus on helping users understand, adapt, and create their own skills based on these examples.

## Repository Structure

```
claude-code-skills-factory/
├── README.md                            # Main documentation (comprehensive guide)
├── CLAUDE.md                            # This file - repository guidance
├── CONTRIBUTING.md                      # Contribution guidelines
├── SECURITY.md                          # Security policies
├── CHANGELOG.md                         # Version history
├── PROJECT_STATUS.md                    # Current project status
├── GISTS.md                             # Public gists for SEO/AEO
├── .archive/                            # Archived/deprecated content
│   └── claude-skills-examples/          # Original example skills (DEPRECATED)
├── documentation/
│   ├── foundation/                      # Core architecture docs
│   │   ├── architecture.md              # System architecture
│   │   ├── mission.md                   # Project mission
│   │   └── roadmap.md                   # Development roadmap
│   ├── operations/                      # Operational docs
│   ├── templates/                       # Factory templates (CRITICAL)
│   │   ├── SKILLS_FACTORY_PROMPT.md     # Generate multi-file Skills
│   │   ├── AGENTS_FACTORY_PROMPT.md     # Generate single-file Agents
│   │   └── PROMPTS_FACTORY_PROMPT.md    # Generate domain-specific prompt builders
│   └── wiki/                            # Wiki documentation source
├── generated-skills/                    # Production-ready generated skills
│   ├── aws-solution-architect/          # AWS architecture and IaC (53 KB)
│   ├── content-trend-researcher/        # Content research (35 KB)
│   ├── ms365-tenant-manager/            # Microsoft 365 admin (40 KB)
│   ├── agent-factory/                   # Agent generation (12 KB)
│   └── prompt-factory/                  # Prompt generation (427 KB, 69 presets)
├── generated-prompts/                   # Example generated prompts
└── generated-skills-test/               # Test workspace for skill generation
    └── social-media-analyzer/           # Test skill
```

## Development Commands & Workflows

### Repository Type: Template & Reference

**IMPORTANT**: This repository is NOT a traditional software project with build/test commands. It's a **template repository** for generating Claude Skills, Agents, and Prompts.

### Common Tasks

#### 1. Generate a New Skill
```bash
# Open the Skills Factory template
open documentation/templates/SKILLS_FACTORY_PROMPT.md

# Or use command line
cat documentation/templates/SKILLS_FACTORY_PROMPT.md

# Fill in your requirements at the bottom and paste entire prompt into Claude
```

#### 2. Generate a New Agent
```bash
# Open the Agents Factory template
open documentation/templates/AGENTS_FACTORY_PROMPT.md

# Fill in requirements and paste into Claude
```

#### 3. Generate a Production Prompt
```bash
# Use the Prompt Factory skill (install first)
cp -r generated-skills/prompt-factory ~/.claude/skills/

# Then in Claude: "I need a prompt for a Senior Full-Stack Engineer"
```

#### 4. Test Generated Skills

**Skills use Python standard library only** - no dependencies required for most skills.

```bash
# Test a Python file from a skill
cd generated-skills/aws-solution-architect/
python3 architecture_designer.py

# Or use Python's interactive mode
python3 -i architecture_designer.py
>>> designer = ArchitectureDesigner(...)
>>> designer.design_serverless_api(...)
```

#### 5. Validate YAML Frontmatter

```bash
# Check YAML frontmatter in SKILL.md files
python3 -c "
import yaml
with open('generated-skills/aws-solution-architect/SKILL.md') as f:
    content = f.read()
    if content.startswith('---'):
        yaml_end = content.find('---', 3)
        yaml_content = content[3:yaml_end]
        data = yaml.safe_load(yaml_content)
        print(f'Valid YAML: name={data[\"name\"]}, description={data[\"description\"]}')
"

# Install yamllint for stricter validation (optional)
pip install yamllint
yamllint .github/workflows/*.yml
```

#### 6. Use @claude in GitHub Issues/PRs

The repository has GitHub Actions integration for Claude Code:

**Trigger Claude on Issues**:
```markdown
@claude Please analyze this bug and suggest a fix
```

**Trigger Claude on Pull Requests**:
```markdown
@claude Review this PR and check for any issues
```

**Allowed commands** (configured in `.github/workflows/claude.yml`):
- `gh issue *` - GitHub issue operations
- `gh pr *` - GitHub pull request operations
- `gh search *` - GitHub search operations

**Permissions**: Only OWNER, MEMBER, or COLLABORATOR can trigger @claude

#### 7. Working with Git

```bash
# Standard git workflow
git checkout -b claude/feature-name-SESSION_ID

# Make changes, then commit
git add .
git commit -m "feat: Add new skill for X"

# Push to remote (must use -u flag)
git push -u origin claude/feature-name-SESSION_ID

# Create PR (using gh CLI)
gh pr create --title "Add new skill" --body "Description here"
```

**Branch naming convention**: Must start with `claude/` and end with session ID to avoid 403 errors on push.

### Python Development Standards

**All Python files follow these conventions:**

```python
# 1. Type hints for all functions
from typing import Dict, List, Optional, Any

def calculate_metrics(data: Dict[str, Any]) -> Dict[str, float]:
    """Calculate metrics from input data.

    Args:
        data: Input data dictionary

    Returns:
        Dictionary of calculated metrics
    """
    pass

# 2. Safe operations (avoid division by zero)
def safe_divide(numerator: float, denominator: float, default: float = 0.0) -> float:
    """Safely divide two numbers, returning default if denominator is zero."""
    if denominator == 0:
        return default
    return numerator / denominator

# 3. Class-based structure for stateful operations
class SkillProcessor:
    """Main processor for skill functionality."""

    def __init__(self, config: Dict[str, Any]):
        self.config = config

    def process(self, input_data: Dict[str, Any]) -> Dict[str, Any]:
        """Process input data and return results."""
        pass
```

### Dependencies

**Most skills have ZERO external dependencies** - they use Python standard library only.

**Example** (from `generated-skills/prompt-factory/requirements.txt`):
```txt
# Prompt Factory - Python Dependencies
# This skill uses only Python standard library modules.
# No third-party packages required.
# Python version: 3.8+
```

**If a skill needs dependencies**, they're documented in the skill's folder as `requirements.txt`.

### File Naming Conventions

- **Skill folders**: `skill-name/` (kebab-case)
- **YAML name field**: `name: skill-name` (kebab-case, MUST match folder)
- **Python files**: `calculate_metrics.py` (snake_case - Python standard)
- **Markdown files**: `SKILL.md`, `HOW_TO_USE.md` (SCREAMING_SNAKE for main files)
- **ZIP files**: `skill-name.zip` (kebab-case)

### GitHub Workflows Reference

The repository uses 11 GitHub Actions workflows:

| Workflow | File | Purpose |
|----------|------|---------|
| **Claude Bot** | `claude.yml` | @claude integration for issues/PRs |
| **Smart Sync** | `smart-sync.yml` | Bidirectional issue/project board sync |
| **Plan Validator** | `plan-validator.yml` | Validates plan task count (5-10 max) |
| **Plan → Tasks** | `plan-to-tasks.yml` | Creates task issues from plans |
| **Task → Subtasks** | `task-to-subtasks.yml` | Creates subtask issues from tasks |
| **Plan Auto-Close** | `plan-auto-close.yml` | Auto-closes completed plans |
| **Hierarchy Dashboard** | `hierarchy-dashboard.yml` | Generates HIERARCHY.md tree |
| **Workflow Health** | `workflow-health.yml` | Monitors system health & rate limits |
| **Issue Triage** | `issue-triage.yml` | Auto-triages and labels issues |
| **PR/Issue Auto-Close** | `pr-issue-auto-close.yml` | Auto-closes related issues on PR merge |
| **Code Review** | `claude-code-review.yml` | Automated code review on PRs |

**View workflow runs**: `gh run list` or visit the Actions tab on GitHub

## Skill Architecture

Each skill follows a standard pattern:

### Skill Definition (.md file)
- **Frontmatter**: `name` and `description` in YAML format
- **Capabilities**: What the skill can do
- **Input Requirements**: What data/format is needed
- **Output Formats**: What the skill produces
- **Scripts**: Python files that implement functionality
- **Best Practices**: Guidelines for using the skill

### Implementation (.py files)
- **Class-based structure**: Main class encapsulates functionality
- **Type hints**: Full typing for clarity and IDE support
- **Safe operations**: Error handling (e.g., `safe_divide` to avoid division by zero)
- **Modular design**: Separate concerns (calculate vs interpret, model vs analyze)

## Production-Ready Skills

The `generated-skills/` folder contains complete, production-ready skills created using the Skills Factory Prompt. These are the primary reference implementations:

### 1. AWS Solution Architect
- **Files**: `SKILL.md`, `architecture_designer.py`, `cost_optimizer.py`, `serverless_stack.py`
- **Purpose**: Expert AWS architecture design for startups - serverless, scalable, cost-effective infrastructure
- **Key Classes**: `ArchitectureDesigner`, `CostOptimizer`, `ServerlessStackBuilder`
- **Pattern**: Architecture design → IaC templates → cost optimization

### 2. Content Trend Researcher
- **Files**: `SKILL.md`, `trend_analyzer.py`, `intent_analyzer.py`, `platform_insights.py`, `outline_generator.py`
- **Purpose**: Multi-platform trend analysis (Google, Reddit, YouTube, Medium, LinkedIn, X, etc.) and data-driven article outline generation
- **Key Classes**: `TrendAnalyzer`, `IntentAnalyzer`, `PlatformInsights`, `OutlineGenerator`
- **Pattern**: Platform trend analysis → user intent analysis → content gaps → SEO-optimized outlines

### 3. Microsoft 365 Tenant Manager
- **Files**: `SKILL.md`, `tenant_setup.py`, `user_management.py`, `powershell_generator.py`
- **Purpose**: Comprehensive M365 tenant administration and PowerShell automation
- **Key Classes**: `TenantManager`, `UserLifecycle`, `PowerShellScriptGenerator`
- **Pattern**: Configuration requirements → PowerShell scripts → validation checklists

### 4. Agent Factory
- **Files**: `SKILL.md`, `agent_generator.py`
- **Purpose**: Generate custom Claude Code agents/sub-agents with enhanced YAML frontmatter, tool patterns, and MCP integration
- **Key Classes**: `AgentGenerator`
- **Pattern**: Agent requirements → YAML validation → agent .md file generation
- **Template**: Uses `documentation/templates/AGENTS_FACTORY_PROMPT.md` for generation

### 5. Prompt Factory
- **Files**: `SKILL.md`, `generate_prompt.py`, `validator.py`, `optimizer.py`, `batch_generator.py`
- **Purpose**: World-class prompt powerhouse generating production-ready mega-prompts for any role, industry, and task through intelligent question flow
- **Key Classes**: `PromptGenerator`, `PromptValidator`, `PromptOptimizer`, `BatchPromptGenerator`
- **Pattern**: 7-question flow → preset selection (69 presets, 15 domains) → quality validation → multi-format output (XML/Claude/ChatGPT/Gemini)
- **Coverage**: 69 comprehensive presets across Technical, Business, Legal, Finance, HR, Design, Customer, Executive, Manufacturing, R&D, Regulatory, Specialized-Technical, Research, Creative-Media domains

### Archived Example Skills

The original example skills have been moved to `.archive/claude-skills-examples/`:
- **Analyzing Financial Statements** - Financial ratio calculation and interpretation
- **Creating Financial Models** - DCF valuation and sensitivity analysis
- **Applying Brand Guidelines** - Corporate branding application

These are kept for historical reference but are **DEPRECATED**. Use the production-ready skills in `generated-skills/` instead.

## Common Development Patterns

### 1. Data Structure
Skills use dictionaries for flexible data input:
```python
financial_data = {
    'income_statement': {...},
    'balance_sheet': {...},
    'cash_flow': {...},
    'market_data': {...}
}
```

### 2. Safe Operations
All calculations use safe divide patterns:
```python
def safe_divide(self, numerator: float, denominator: float, default: float = 0.0) -> float:
    if denominator == 0:
        return default
    return numerator / denominator
```

### 3. Type Annotations
Full typing for clarity:
```python
def calculate_profitability_ratios(self) -> Dict[str, float]:
```

### 4. Configuration Constants
Brand/style information stored as class constants:
```python
COLORS = {
    'primary': {'acme_blue': {'hex': '#0066CC', 'rgb': (0, 102, 204)}},
    ...
}
```

## How Skills Work

1. **Skill Discovery**: Claude scans available skills based on task description
2. **Minimal Loading**: Only loads necessary files when skill matches
3. **Execution**: Runs Python scripts using Claude's code execution environment
4. **Composability**: Multiple skills can work together
5. **Portability**: Same skill works across Claude apps, Claude Code, and API

## Customization Guidelines

When helping users adapt these skills:

1. **Modify the frontmatter**: Change `name` and `description` to match their use case
2. **Update brand constants**: Replace Acme Corporation with their company details
3. **Adjust calculations**: Modify ratio calculations or financial assumptions for their industry
4. **Add new capabilities**: Extend classes with additional methods
5. **Simplify**: Remove unnecessary features they won't use

## Key Principles

- **Don't overengineer**: Skills should be as simple as possible while solving the problem
- **Edit existing**: When making changes, prefer editing existing skill files over creating new ones
- **Validate inputs**: Always check for missing/invalid data before calculations
- **Document assumptions**: Financial models especially need clear assumption documentation
- **Industry context**: Many calculations (ratios, valuations) require industry-specific interpretation

## Templates for Generation

The `documentation/templates/` folder contains three powerful prompt templates:

### SKILLS_FACTORY_PROMPT.md
- **Purpose**: Generate complete Claude Skills (folders with SKILL.md + Python files)
- **Use for**: Creating capabilities like financial analysis, content research, data processing
- **Output**: Skill folders with SKILL.md, Python files, samples, and ZIP files
- **Location**: Skills go in `.claude/skills/` or `~/.claude/skills/`

### AGENTS_FACTORY_PROMPT.md
- **Purpose**: Generate Claude Code agents/sub-agents (single .md files)
- **Use for**: Creating specialized agents like code reviewers, developers, testers
- **Output**: Agent .md files with enhanced YAML frontmatter (color, field, expertise, MCP tools)
- **Location**: Agents go in `.claude/agents/` or `~/.claude/agents/`

### PROMPTS_FACTORY_PROMPT.md
- **Purpose**: Generate domain-specific prompt builders (complete prompt generation systems)
- **Use for**: Creating specialized prompt builders for specific industries (Healthcare, Legal, FinTech, etc.)
- **Output**: Complete prompt builder systems with 10-20 role presets, custom 7-question flow, domain compliance rules, and multi-format output (XML/Claude/ChatGPT/Gemini)
- **Example**: Generate "Healthcare Prompt Builder" with 15 medical role presets, HIPAA compliance, clinical documentation standards

**Key Differences:**
- **Skills** = Multi-file capabilities (folders with SKILL.md + Python files)
- **Agents** = Single-file specialists (.md with YAML frontmatter)
- **Prompts** = Domain-specific prompt generation systems (meta-prompts that create mega-prompts)

## Installation

Users can install these skills and agents:

**Skills**:
- **Claude Code**: Copy skill folder to `~/.claude/skills/`
- **Claude Apps**: Use the "skill-creator" skill to import
- **API**: Use the `/v1/skills` endpoint

**Agents**:
- **Claude Code Project**: Copy .md file to `.claude/agents/`
- **Claude Code Personal**: Copy .md file to `~/.claude/agents/`
- **CLI**: Use `--agents` flag for session-specific agents

## High-Level Architecture

### Three-Tier Factory System

This repository implements a **three-tier factory system** for generating AI capabilities:

```
┌─────────────────────────────────────────────────────────────┐
│                    1. Skills Factory                         │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Input: Business requirements, use cases            │    │
│  │  Output: Multi-file skill packages                  │    │
│  │  Location: generated-skills/                        │    │
│  │  Format: SKILL.md + Python files + samples + ZIP    │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    2. Agents Factory                         │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Input: Agent role, tools, expertise level          │    │
│  │  Output: Single-file agent specifications           │    │
│  │  Location: .claude/agents/                          │    │
│  │  Format: .md file with YAML frontmatter             │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    3. Prompts Factory                        │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Input: Role, industry, task complexity             │    │
│  │  Output: Production mega-prompts (XML/Claude/etc)   │    │
│  │  Location: generated-prompts/                       │    │
│  │  Format: Multi-format prompt files                  │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction

```
User Request
    │
    ├─→ Need multi-file capability? → Use SKILLS_FACTORY_PROMPT.md
    │                                   → Generate skill folder
    │                                   → Install to ~/.claude/skills/
    │
    ├─→ Need specialized agent? → Use AGENTS_FACTORY_PROMPT.md
    │                             → Generate agent .md file
    │                             → Install to .claude/agents/
    │
    └─→ Need production prompt? → Use Prompt Factory skill
                                  → Generate mega-prompt
                                  → Copy to Claude/ChatGPT/Gemini
```

### GitHub Automation Hierarchy

The repository uses a sophisticated automation system:

1. **Plan Validation** → Ensures plans have 5-10 tasks (prevents rate limit issues)
2. **Plan-to-Tasks** → Creates individual task issues from plan checklists
3. **Task-to-Subtasks** → Creates subtask issues when `needs-subtasks` label added
4. **Smart Sync** → Bidirectional sync between issues and project board (10s debounce, circuit breaker)
5. **Plan Auto-Close** → Automatically closes plans when all tasks completed
6. **Hierarchy Dashboard** → Generates visual tree of all plans/tasks/subtasks
7. **Workflow Health** → Monitors rate limits and workflow success rates
8. **Claude Bot** → Responds to @claude mentions in issues/PRs

**Rate Limit Protection**: Smart debouncing, circuit breakers, and 5-10 task limits prevent API exhaustion.

### Data Flow Architecture

**Skill Generation Flow**:
```
User fills template → Claude processes → Generates SKILL.md + Python files
→ Creates samples → Packages as ZIP → User installs to ~/.claude/skills/
→ Claude auto-discovers based on task matching
```

**Agent Generation Flow**:
```
User specifies requirements → YAML frontmatter generated → Agent .md created
→ User installs to .claude/agents/ → Claude auto-invokes when description matches
```

**Prompt Generation Flow**:
```
User requests role → 7-question flow → Preset selection (69 presets)
→ Template synthesis → Quality validation → Multi-format output
→ User copies to LLM of choice
```

### Security Architecture

**Four-Layer Security Model**:
1. **Access Control** - GitHub permissions, API key management
2. **Code Security** - No eval/exec, safe operations, type checking
3. **Runtime Security** - Sandboxed execution, resource limits, tool restrictions
4. **Data Security** - No sensitive data in templates, encryption at rest

### Key Architectural Principles

1. **Simplicity First** - Keep architecture as simple as possible
2. **Modularity** - Loosely coupled, independently deployable components
3. **Extensibility** - Easy to add new templates and patterns
4. **Reliability** - Fault-tolerant with graceful degradation
5. **Performance** - Optimized for developer experience and generation speed

**For detailed architecture**, see [documentation/foundation/architecture.md](documentation/foundation/architecture.md)

## References

- **Repository Documentation**:
  - [README.md](README.md) - Comprehensive overview and quick start
  - [CONTRIBUTING.md](CONTRIBUTING.md) - Contribution guidelines
  - [SECURITY.md](SECURITY.md) - Security policies and best practices
  - [CHANGELOG.md](CHANGELOG.md) - Version history
  - [PROJECT_STATUS.md](PROJECT_STATUS.md) - Current status
  - [GISTS.md](GISTS.md) - Public gists for SEO/AEO

- **Architecture & Foundation**:
  - [documentation/foundation/architecture.md](documentation/foundation/architecture.md) - Complete system architecture
  - [documentation/foundation/mission.md](documentation/foundation/mission.md) - Project mission
  - [documentation/foundation/roadmap.md](documentation/foundation/roadmap.md) - Development roadmap

- **Templates**:
  - [documentation/templates/SKILLS_FACTORY_PROMPT.md](documentation/templates/SKILLS_FACTORY_PROMPT.md) - Skills generation
  - [documentation/templates/AGENTS_FACTORY_PROMPT.md](documentation/templates/AGENTS_FACTORY_PROMPT.md) - Agents generation
  - [documentation/templates/PROMPTS_FACTORY_PROMPT.md](documentation/templates/PROMPTS_FACTORY_PROMPT.md) - Prompts generation

- **External Resources**:
  - Anthropic Skills docs: https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview
  - Anthropic Agents docs: https://docs.claude.com/en/docs/claude-code/agents
  - Skills marketplace: https://github.com/anthropics/skills
