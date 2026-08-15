# Knowledge Base
> Man follows earth, earth follows heaven, heaven follows the Way, and the Way follows what is so of itself.
> — *Tao Te Ching*, Chapter 25
A personal library for **engineering and governance in the digital age**. Tools come and go. What is worth keeping is a clearer answer to *why things are this way*: where computing came from, how systems stand, how technology earns trust, how intelligence should work with us, and how value wins in the market.
This is not a pile of notes. It is a furnace for thinking.
The Chinese README is the canonical source: [xiaxinyu/knowledge_base](https://github.com/xiaxinyu/knowledge_base).
---
## Three disciplines
Read in this order. Do not reverse it.
| Discipline | Aim | In practice |
|------------|-----|-------------|
| **Sense the tide** | See the long arc before you act | Computing and organizations evolve for reasons. A new paradigm usually appears because the last one hit its limit. |
| **Hold the principles** | Keep what lasts | Architecture, governance, and design are honest answers to real constraints—not fashion. |
| **Refine the craft** | Make principles usable | Turn judgment into roles, process, platforms, guardrails, and pilots that an organization can actually run. |
Without the tide, you mistake marketing for law.  
Without principles, you fix parts and harm the whole.  
Without craft, you talk well and ship nothing.  
Craft without the first two is speed in the wrong direction.
> Complexity does not disappear. It only moves.  
> Governance is not a cage. It is the language of trust.
---
## Five threads
| Thread | Question | Discipline | Spirit |
|--------|----------|------------|--------|
| **Chronicle** | Where did computing come from? | Tide | Know the source, then you know the path |
| **Architecture** | How do systems stand? | Principles | Complexity is not destroyed; it is relocated |
| **Governance** | How does technology earn trust? | Principles | Balance value, risk, and resources |
| **Paradigm** | How should intelligence collaborate? | Craft | Tools amplify strength—and weakness |
| **Strategy** | How does value win? | Craft | Industry penetration and cultural translation |
Every essay aims for four things: **clear terms, checkable history, sourced judgment, and a path you can pilot**.
---
## How the library is organized
Essays are not listed by date. They follow a climbing path: **tide → principles → craft**.
The folders use **Johnny Decimal** numbering. The tens digit is the domain. The ones digit is reading order inside that domain. Spare numbers are left open so new essays can be inserted later without renaming the old ones.
| Code | Folder | Thread | Start here if you want to know… |
|------|--------|--------|----------------------------------|
| **10** | `10-chronicle/` | Chronicle | …how computing became an on-demand pool |
| **20** | `20-architecture/` | Architecture | …how enterprise, service, and control planes are built |
| **30** | `30-governance/` | Governance | …whether technology creates verifiable business results |
| **40** | `40-paradigm/` | Paradigm | …how AI changes engineering, operations, and tools |
| **50** | `50-strategy/` | Strategy | …how AI reshapes competition and how brands cross cultures |
Reserved for later: **60** culture & brand, **70** operations & quality, **80** security & risk, **90** method & meta-knowledge.
### File names
{domain}{seq}-{topic}-{genre}.md

- **Domain + sequence** — cluster and reading order. Inside a domain: concept → evolution → principles → practice.
- **Topic** — a standard IT or management term, not a vague word like `notes`.
- **Genre** — the *kind* of knowledge, so you can scan the shelf:
| Genre | Meaning |
|-------|---------|
| `chronicle` | A history told in time |
| `treatise` | A full map of a subject |
| `evolution` | How styles move from generation to generation |
| `doctrine` | Design principles that should not drift |
| `framework` | A standard you can implement |
| `case-study` | One organization, diagnosed and improved |
| `philosophy` | A line of thought from tradition to today |
| `paradigm` | A proposed operating system for work |
| `playbook` | Division of labor, architecture, pilots, and measures |
| `strategy` | Industry shock, moats, and path choice |
| `translation` | How meaning crosses cultures |
---
## Catalog
### 10 · Chronicle
| ID | Essay | Core claim |
|----|-------|------------|
| 10 | [Computing Cloud Chronicle](https://github.com/xiaxinyu/knowledge_base/blob/main/10-chronicle/10-computing-cloud-chronicle.md) | Computing moved from special-purpose machines to a shared, on-demand pool—from punch tape to cloud native and AIGC. |
### 20 · Architecture
| ID | Essay | Core claim |
|----|-------|------------|
| 20 | [Enterprise Architecture Treatise](https://github.com/xiaxinyu/knowledge_base/blob/main/20-architecture/20-enterprise-architecture-treatise.md) | Enterprise architecture translates strategy into executable business and IT arrangements. |
| 21 | [Service Architecture Evolution](https://github.com/xiaxinyu/knowledge_base/blob/main/20-architecture/21-service-architecture-evolution.md) | Complexity does not vanish. It migrates—from monolith to SOA, microservices, cloud native, and serverless. |
| 22 | [Distributed Consistency Treatise](https://github.com/xiaxinyu/knowledge_base/blob/main/20-architecture/22-distributed-consistency-treatise.md) | Once data crosses nodes, you choose between strong consistency and continuous availability. |
| 23 | [Kubernetes Control-Plane Doctrine](https://github.com/xiaxinyu/knowledge_base/blob/main/20-architecture/23-kubernetes-control-plane-doctrine.md) | Kubernetes is a distributed control computer: declarative APIs, control loops, and layered self-healing. |
### 30 · Governance
| ID | Essay | Core claim |
|----|-------|------------|
| 30 | [COBIT IT Governance Framework](https://github.com/xiaxinyu/knowledge_base/blob/main/30-governance/30-cobit-it-governance-framework.md) | The real question is not “did the system go live?” but “did technology create a result the business can verify?” |
| 31 | [Platform Service Quality Case Study](https://github.com/xiaxinyu/knowledge_base/blob/main/30-governance/31-platform-service-quality-case-study.md) | Platform quality can be defined, proven, and turned into a management result—not only a technical one. |
### 40 · Paradigm
| ID | Essay | Core claim |
|----|-------|------------|
| 40 | [Unix–Agent Stateless Philosophy](https://github.com/xiaxinyu/knowledge_base/blob/main/40-paradigm/40-unix-agent-stateless-philosophy.md) | Good tools are focused, composable, and observable. Sometimes forgetting is stronger than memory. |
| 41 | [AI Engineering Paradigm](https://github.com/xiaxinyu/knowledge_base/blob/main/40-paradigm/41-ai-engineering-paradigm.md) | AI makes the individual faster. The hard problem is whether the organization has a new way to absorb that speed. |
| 42 | [Agentic SRE Operations Playbook](https://github.com/xiaxinyu/knowledge_base/blob/main/40-paradigm/42-agentic-sre-operations-playbook.md) | SLM, LLM, and Agent should split the work. The honest prize is a shorter, evidence-based MTTR—not unattended magic. |
### 50 · Strategy
| ID | Essay | Core claim |
|----|-------|------------|
| 50 | [AI Industry Disruption Strategy](https://github.com/xiaxinyu/knowledge_base/blob/main/50-strategy/50-ai-industry-disruption-strategy.md) | Cheaper prediction is not the same as better judgment. Moats move toward data, process, and an enterprise operating system for agents. |
| 51 | [Brand Cultural Translation](https://github.com/xiaxinyu/knowledge_base/blob/main/50-strategy/51-brand-cultural-translation.md) | Across cultures, a brand should take less of a discount and create more of a premium. |
---
## How to read and write
- **Read the tide first.** Ask *why this appeared now*, then record *what it is*. Structure before trivia.
- **Write from principles.** Mark what is fact, what is a standard, and what is a personal proposal. Prefer sources you can check.
- **Use the craft.** Knowledge that never enters a decision is decoration.
Heraclitus said no one steps in the same river twice. Technology is that river: the surface is new, the bed remains. This library keeps the bed—principles, trade-offs, and design wisdom that survived contact with time.
---
## A closing note
Computing changes. Architecture changes. Governance changes. The human–machine bond changes. So does the language of competition.
What does not change is a few honest admissions:
- complexity will not vanish;
- organizations are harder to change than individuals;
- forgetting is sometimes more powerful than memory;
- governance is the language of trust, not a chain for auditors.
Sense the tide. Hold the principles. Refine the craft. Together they keep you from rushing, and from standing still.
If these pages spare a later reader a little wandering in the fog—or add one extra moment of clarity before a hard choice—that is enough.
> In learning, one gains day by day. In the Way, one loses day by day. Lose and lose again, until there is non-action; through non-action, nothing is left undone.
> — *Tao Te Ching*, Chapter 48