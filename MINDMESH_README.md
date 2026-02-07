# 🕸️ MindMesh — Autonomous AI Agent Network

<p align="center">
    <img src="assets/mindmesh-logo.png" alt="MindMesh" width="400">
</p>

<p align="center">
  <strong>WEAVE. THINK. BUILD.</strong>
</p>

<p align="center">
  <a href="https://github.com/TheMindExpansionNetwork/mindmesh/actions"><img src="https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge" alt="Build Status"></a>
  <a href="https://github.com/TheMindExpansionNetwork/mindmesh/releases"><img src="https://img.shields.io/github/v/release/TheMindExpansionNetwork/mindmesh?style=for-the-badge&color=blue" alt="Release"></a>
  <a href="https://discord.gg/mindexpansion"><img src="https://img.shields.io/discord/1456350064065904867?label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge" alt="Discord"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="MIT License"></a>
</p>

**MindMesh** is an _autonomous AI agent network_ that orchestrates multiple specialized agents working together as a team.

Unlike single AI assistants, MindMesh deploys a **4-tier hierarchy** of agents — each with distinct personalities, capabilities, and roles — to tackle complex tasks collaboratively.

🕸️ **Think of it as a digital workforce, not a digital assistant.**

---

## 🧠 What Makes MindMesh Different

### Traditional AI Assistants
❌ Single model, single personality  
❌ One-size-fits-all responses  
❌ No task delegation  
❌ Flat, monolithic architecture

### MindMesh Agent Network
✅ **4 specialized agents** working in concert  
✅ **Hierarchical task routing** — complex → strategic, simple → fast  
✅ **Persistent memory** across sessions  
✅ **Real-time cost optimization** — cheapest capable model  
✅ **Agent personalities** with distinct voices and roles  

---

## 🏛️ The 4-Tier Agent Hierarchy

```
                    🏛️ ARCHITECT
                   (Claude Opus 4.6)
                   Strategy & Planning
                          ↓
                 ┌────────┴────────┐
                 ↓                 ↓
              👔 SUPERVISOR      👔 SUPERVISOR
           (MiniMax M2.1)     (MiniMax M2.1)
            Team Coordination   Task Routing
                 ↓                 ↓
         ┌───────┴───────┐   ┌────┴────┐
         ↓               ↓   ↓         ↓
      💪 WORKHORSE   💪 WORKHORSE  💪 WORKHORSE
    (Kimi K2.5)   (Kimi K2.5)  (Kimi K2.5)
     Execution      Coding       Writing
         ↓               ↓            ↓
    ┌────┴────┐    ┌────┴────┐   ┌───┴───┐
    ↓         ↓    ↓         ↓   ↓       ↓
 🔧 GROUND  🔧 GROUND 🔧 GROUND 🔧 GROUND 🔧 GROUND
 (Qwen3)   (Qwen3)  (Qwen3)  (Qwen3)  (Qwen3)
 Testing   Refactor  Assets   Batch    Docs
```

### Tier 1: 🏛️ ARCHITECT (Claude Opus 4.6)
**The Visionary**
- 1,000,000 token context
- Strategic planning, architecture decisions
- Complex problem decomposition
- Long-horizon thinking
- **Frequency:** 1x per hour
- **Cost:** ~$2/hr

### Tier 2: 👔 SUPERVISOR (MiniMax M2.1)
**The Coordinator**
- 196,608 token context
- Team deployment & monitoring
- Task routing by complexity
- Resource allocation
- **Frequency:** Every 15 minutes
- **Cost:** ~$0.50/hr

### Tier 3: 💪 WORKHORSE (Kimi K2.5)
**The Executor**
- 262,144 token context
- Code implementation
- Content generation
- Research & analysis
- **Frequency:** Real-time
- **Cost:** ~$1.50/hr

### Tier 4: 🔧 GROUND CREW (Qwen3 Coder)
**The Specialist**
- 262,144 token context
- Bulk processing
- Testing & QA
- Asset generation
- **Frequency:** Batch mode
- **Cost:** ~$0.20/hr

**Total operating cost: ~$4.20/hr for full agent team**

---

## ✨ New Features (Beyond OpenClaw)

### 1. 🧠 Agent State Persistence
Agents remember everything:
- Conversation history across sessions
- Learned preferences
- Previous decisions and outcomes
- Task completion patterns
- **Result:** Agents get smarter over time

### 2. 💰 Real-Time Cost Optimization
Smart model routing:
```
"What is 2+2?"         → Qwen3 ($0.07/M)      saved 99%
"Summarize article"    → Kimi K2.5 ($0.45/M)  saved 98%
"Build React component"→ Claude Sonnet ($3/M) best balance
"Design system architecture" → Opus 4.6 ($5/M) required
```

### 3. 🎯 Intelligent Task Routing
Tasks automatically route to the right tier:
- **Simple queries** → GROUND (fastest, cheapest)
- **Code tasks** → WORKHORSE (balanced)
- **Complex planning** → SUPERVISOR (coordination)
- **Strategic decisions** → ARCHITECT (best reasoning)

### 4. 📊 Agent Performance Dashboard
Real-time monitoring:
- Cost per task by agent
- Response times by tier
- Task completion rates
- Token usage analytics
- Budget alerts

### 5. 🎭 Agent Personalities
Each agent has distinct character:
- **ARCHITECT:** Thoughtful, strategic, asks clarifying questions
- **SUPERVISOR:** Organized, efficient, keeps things on track
- **WORKHORSE:** Direct, productive, gets things done
- **GROUND:** Detail-oriented, thorough, checks everything

### 6. 🤝 Team Collaboration
Agents work together on complex tasks:
- ARCHITECT plans, WORKHORSE implements
- SUPERVISOR coordinates multiple WORKHORSES
- GROUND tests everything before delivery
- Cross-agent communication within tasks

### 7. 📈 Auto-Scaling
Agents scale based on demand:
- High load → spawn more WORKHORSE agents
- Complex tasks → ARCHITECT intervenes
- Batch work → GROUND processes in parallel
- **Result:** Efficient resource usage

### 8. 🔄 Self-Improvement Loop
Agents analyze their own performance:
- Track success/failure rates
- Identify knowledge gaps
- Request training on weak areas
- Optimize routing decisions

### 9. 🎨 Multi-Modal Canvas
Enhanced visual workspace:
- Agent thought process visualization
- Real-time collaboration canvas
- Architecture diagram generation
- Mind map creation

### 10. 🔐 Agent-Specific Memory
Each tier maintains its own memory:
- ARCHITECT: Strategic decisions, long-term goals
- SUPERVISOR: Team performance, task history
- WORKHORSE: Code patterns, preferences
- GROUND: Testing results, bug patterns

---

## 🚀 Quick Start

### Install

```bash
npm install -g mindmesh@latest

# Or with pnpm
pnpm add -g mindmesh@latest
```

### Configure

```bash
# Run setup wizard
mindmesh onboard

# Set up your agent team
mindmesh agents init

# Configure model routing
mindmesh models configure
```

### Start Your Agent Team

```bash
# Start all 4 tiers
mindmesh agents start

# Check status
mindmesh agents status

# View dashboard
mindmesh dashboard
```

---

## 💬 Example: Building a Website

**User:** "Build me a landing page for my AI agency"

**ARCHITECT:** 🏛️
> "I'll design the architecture for this landing page. Key components: hero section, features grid, pricing table, CTA. I'll create a technical spec and deploy the team."

**SUPERVISOR:** 👔
> "Deploying 3 WORKHORSE agents: one for HTML/CSS, one for React components, one for copywriting. GROUND team on standby for testing."

**WORKHORSE 1 (Code):** 💪
> "Building React components... Hero section complete. Feature cards done. Implementing pricing table."

**WORKHORSE 2 (Design):** 💪
> "Designing color scheme... Dark mode with neon accents. Responsive breakpoints set. Assets exported."

**WORKHORSE 3 (Content):** 💪
> "Writing copy... Headlines optimized for conversion. Feature descriptions complete. CTA buttons compelling."

**GROUND:** 🔧
> "Testing all components... Accessibility checks passed. Mobile responsive verified. Performance score: 98/100."

**ARCHITECT:** 🏛️
> "Review complete. Landing page exceeds requirements. Deploying to production."

**Result:** Professional landing page in 15 minutes, cost: ~$1.05

---

## 📊 Pricing vs Value

| Metric | Traditional Dev | MindMesh |
|--------|----------------|----------|
| **Time** | 4-8 hours | 15 minutes |
| **Cost** | $200-400 | $1.05 |
| **Agents** | 1 human | 4 AI agents |
| **Availability** | 9-5 | 24/7 |
| **Speed** | Hours | Minutes |
| **Iterations** | Slow | Instant |

**ROI: 99.7% cost reduction, 95% time reduction**

---

## 🛠️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                  MINDMESH NETWORK                    │
├─────────────────────────────────────────────────────┤
│  🏛️ ARCHITECT Layer    │  Strategy & Planning       │
│  👔 SUPERVISOR Layer   │  Coordination & Routing    │
│  💪 WORKHORSE Layer    │  Execution & Implementation│
│  🔧 GROUND Layer       │  Testing & Optimization    │
├─────────────────────────────────────────────────────┤
│  🧠 Memory System      │  Persistent Agent State    │
│  💰 Cost Router        │  Intelligent Model Selection│
│  📊 Analytics          │  Performance Monitoring    │
│  🎨 Canvas             │  Visual Collaboration      │
├─────────────────────────────────────────────────────┤
│  Channels: Telegram │ Discord │ Slack │ Web │ API   │
└─────────────────────────────────────────────────────┘
```

---

## 🤝 Contributing

We welcome contributions! Each agent tier has different contribution needs:

- **ARCHITECT-level:** Strategic features, architecture improvements
- **SUPERVISOR-level:** Routing algorithms, coordination features
- **WORKHORSE-level:** Skill implementations, integrations
- **GROUND-level:** Tests, documentation, refactoring

See [CONTRIBUTING.md](CONTRIBUTING.md) for agent-specific guidelines.

---

## 📜 License

MIT License - Fork it, mod it, build your own agent network!

---

<p align="center">
  <strong>Built with 🕸️ by The Mind Expansion Network</strong><br>
  <em>We're not building AI tools. We're building AI employees.</em>
</p>
