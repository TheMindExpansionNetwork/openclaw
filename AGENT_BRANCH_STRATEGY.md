# 🍴 OpenClaw Fork - Agent Branch Strategy

## Repository
- **Your Fork:** https://github.com/TheMindExpansionNetwork/openclaw
- **Upstream:** https://github.com/openclaw/openclaw
- **Local:** `/home/ubuntu/clawd/skills/openclaw`

---

## 🌿 BRANCH STRATEGY

### Main Branches

| Branch | Purpose | Protection |
|--------|---------|------------|
| `main` | Production releases | 🔒 Protected |
| `develop` | Integration branch | 🔒 Protected |
| `mindexpansion` | Your custom features | ✅ Active dev |

### Feature Branches

| Pattern | Purpose | Example |
|---------|---------|---------|
| `feature/*` | New features | `feature/agent-stack` |
| `agent/*` | Agent-specific | `agent/architect-ui` |
| `fix/*` | Bug fixes | `fix/routing-bug` |
| `docs/*` | Documentation | `docs/api-guide` |

---

## 🤖 AGENT GIT WORKFLOW

### 1. ARCHITECT (Claude Opus) - Strategy
**Role:** High-level design, architecture decisions

```bash
# Create strategic branch
git checkout -b feature/agent-orchestration

# Commit with architect emoji
🏛️ feat: Design 4-tier agent hierarchy
🏛️ docs: Add architecture diagrams
```

### 2. SUPERVISOR (MiniMax M2.1) - Coordination
**Role:** Task breakdown, integration, reviews

```bash
# Coordinate feature branches
git checkout develop
git merge feature/agent-orchestration

# Commit with supervisor emoji
👔 chore: Merge agent feature branches
👔 fix: Resolve merge conflicts
```

### 3. WORKHORSE (Kimi K2.5) - Implementation
**Role:** Write code, implement features

```bash
# Work on feature branch
git checkout -b feature/routing-logic

# Regular commits
💪 feat: Implement agent routing algorithm
💪 feat: Add cost optimization
💪 test: Add unit tests for routing
```

### 4. GROUND CREW (Qwen3 Coder) - Testing/Refactoring
**Role:** Testing, refactoring, documentation

```bash
# Refactoring branch
git checkout -b refactor/cleanup

# Commits
🔧 refactor: Clean up routing code
🔧 docs: Update API documentation
🔧 test: Add integration tests
```

---

## 📝 COMMIT CONVENTION

### Format
```
<emoji> <type>: <description>

[optional body]

[optional footer]
```

### Agent Emojis

| Agent | Emoji | Usage |
|-------|-------|-------|
| ARCHITECT | 🏛️ | Architecture, strategy |
| SUPERVISOR | 👔 | Coordination, reviews |
| WORKHORSE | 💪 | Features, implementation |
| GROUND | 🔧 | Tests, refactoring, docs |

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Code refactoring |
| `test` | Tests |
| `chore` | Maintenance |
| `agent` | Agent-specific |

### Examples

```bash
🏛️ feat: Add 4-tier agent hierarchy
👔 chore: Merge feature branches into develop
💪 feat: Implement OpenRouter model routing
💪 fix: Resolve model fallback issue
🔧 refactor: Optimize cost calculation
🔧 test: Add agent integration tests
🔧 docs: Update README with agent setup
```

---

## 🔄 DAILY WORKFLOW

### Morning (9:00 AM) - ARCHITECT

```bash
# 1. Sync with upstream
cd /home/ubuntu/clawd/skills/openclaw
./update-from-upstream.sh

# 2. Create daily branch
git checkout -b feature/$(date +%Y%m%d)-agent-updates

# 3. Plan the day
🏛️ docs: Add daily sprint plan
```

### Midday - WORKHORSE

```bash
# 1. Implement features
git checkout feature/$(date +%Y%m%d)-agent-updates

# 2. Code with regular commits
💪 feat: Add agent initialization logic
💪 feat: Implement task routing
💪 test: Add routing tests

# 3. Push regularly
git push origin feature/$(date +%Y%m%d)-agent-updates
```

### Afternoon - GROUND CREW

```bash
# 1. Testing & cleanup
git checkout feature/$(date +%Y%m%d)-agent-updates

# 2. Refactor and test
🔧 refactor: Clean up agent code
🔧 test: Add edge case tests
🔧 docs: Update API docs

# 3. Final push
git push origin feature/$(date +%Y%m%d)-agent-updates
```

### Evening (5:00 PM) - SUPERVISOR

```bash
# 1. Review and merge
git checkout develop
git merge feature/$(date +%Y%m%d)-agent-updates

# 2. Create PR to main
gh pr create --title "Agent Stack Updates $(date +%Y-%m-%d)" \
  --base main --head develop

👔 chore: Merge daily agent updates
```

---

## 🚀 COMMANDS CHEAT SHEET

### Setup
```bash
cd /home/ubuntu/clawd/skills/openclaw
git remote -v
```

### Update from Upstream
```bash
./update-from-upstream.sh
```

### Create Feature Branch
```bash
git checkout -b feature/my-feature
git push -u origin feature/my-feature
```

### Daily Sync
```bash
git fetch upstream
git merge upstream/main
git push origin main
```

### Commit with Agent Emoji
```bash
git add .
git commit -m "💪 feat: Description of change"
git push
```

### Create PR
```bash
gh pr create --title "Feature Title" --body "Description"
```

---

## 📁 REPO STRUCTURE

```
openclaw/
├── .agent/              # Agent configurations
├── .agents/             # Agent definitions
├── docs/                # Documentation
├── src/                 # Source code
├── skills/              # Skill templates
├── scripts/             # Utility scripts
├── update-from-upstream.sh  # Sync script
└── AGENT_BRANCH_STRATEGY.md # This file
```

---

## 🎯 CUSTOMIZATION AREAS

### Files to Modify

| File | Purpose | Agent |
|------|---------|-------|
| `src/models/` | Add new models | WORKHORSE |
| `src/agents/` | Agent logic | WORKHORSE |
| `skills/` | New skills | WORKHORSE |
| `docs/` | Documentation | GROUND |
| `README.md` | Main docs | ARCHITECT |

### Branches to Create

```bash
# Agent Stack Integration
git checkout -b feature/agent-stack-integration

# Custom Models
git checkout -b feature/custom-models

# UI Improvements
git checkout -b feature/mindexpansion-ui

# Documentation
git checkout -b docs/agent-guide
```

---

## ⚠️ IMPORTANT NOTES

1. **Never commit directly to `main`** - Always use PRs
2. **Keep `develop` in sync** with upstream regularly
3. **Use agent emojis** in all commits
4. **Push frequently** - Don't lose work
5. **Test before merging** - Run full test suite

---

## 🔗 QUICK LINKS

- **Your Fork:** https://github.com/TheMindExpansionNetwork/openclaw
- **Upstream:** https://github.com/openclaw/openclaw
- **ForkIt:** `/home/ubuntu/clawd/skills/forkit/`
- **ClawRouter:** `/home/ubuntu/clawd/skills/ClawRouter/`

---

**Fork it, mod it, ship it!** 🍴🏛️
