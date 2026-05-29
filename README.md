# CC Teams - Full-Stack Development Team Collaboration Skill

A Claude Code skill that orchestrates a full-stack development team with 5 specialized roles, enabling complex feature development through structured collaboration workflows.

## Overview

CC Teams transforms Claude Code into a team lead coordinating multiple AI agents, each with distinct responsibilities. It's designed for full-stack projects requiring frontend-backend separation and structured development processes.

## Key Features

- **5 Specialized Roles**: Architect, Product Designer, Backend Developer, Frontend Developer, and QA Tester
- **Team Lead Coordination**: Central hub for task routing and complexity assessment
- **Visual Kanban Board**: HTML-based requirement board with 3 columns (To Do / In Progress / Done)
- **Complex Feature Workflow**: Design → Architecture → Parallel Development → Testing
- **Two Operation Modes**: Full team mode or single-role mode
- **Automatic Environment Setup**: Checks and configures tmux, Agent Teams, and project namespaces

## Roles & Responsibilities

| Role | Responsibilities | Deliverables |
|------|-----------------|--------------|
| **Architect** | System design, tech stack, API design, database design | Architecture docs, API specs, DB schemas |
| **Product Designer** | Requirements analysis, prototyping, UI/UX design | Requirements doc, static pages (HTML/CSS), interaction specs |
| **Backend Developer** | API development, database operations, business logic | Backend code, APIs, migration scripts |
| **Frontend Developer** | Page development, component implementation, API integration | Frontend code, components, stylesheets |
| **QA Tester** | Functional testing, integration testing, bug reporting | Test cases, bug reports, test reports |

## How It Works

### Complex Feature Workflow

```
User Requirement
       ↓
Team Lead Assessment
       ↓
┌─────────────────────────────────────┐
│ Complex Feature                     │
│                                     │
│  Product Designer (frontend-design) │
│         ↓                           │
│  Architect (architecture design)    │
│         ↓                           │
│  ┌──────┴──────┐                    │
│  ↓             ↓                    │
│ Backend Dev  Frontend Dev           │
│  └──────┬──────┘                    │
│         ↓                           │
│  QA Tester (verification)           │
└─────────────────────────────────────┘
```

### Communication Protocol

All roles communicate exclusively through the Team Lead:
- Team Lead → Roles: tmux send-keys injection
- Roles → Team Lead: SendMessage
- Direct role-to-role communication is prohibited

## Installation

1. Install tmux:
   ```bash
   # macOS
   brew install tmux

   # Ubuntu/Debian
   sudo apt install tmux
   ```

2. The skill automatically checks and configures:
   - Agent Teams feature in `~/.claude/settings.json`
   - tmux split-pane mode
   - tmux window numbering in `~/.tmux.conf`

## Usage

1. Invoke the skill:
   ```
   /cc-teams
   ```

2. Choose operation mode:
   - **Teams Mode**: Full 5-role team with parallel agents
   - **Single Role Mode**: Work as one specific role

3. Provide your requirements to the Team Lead

4. The team will automatically:
   - Assess complexity
   - Route tasks to appropriate roles
   - Coordinate parallel development
   - Conduct testing and verification

## Project Structure

```
cc-teams-skill/
├── SKILL.md              # Main skill definition
├── roles.json            # Role configuration
├── assets/               # Static assets
├── references/           # Reference materials
├── scripts/              # Utility scripts
└── 需求池.html.template  # Kanban board template
```

## Requirements

- Claude Code with Agent Teams feature enabled
- tmux installed and configured
- Git repository (for project namespace calculation)

## Best Practices

1. **Let Team Lead assess complexity** before starting work
2. **Follow the workflow** for complex features
3. **Use the Kanban board** to track progress
4. **Communicate through Team Lead** only
5. **Save static pages** for frontend development reference

## License

MIT
