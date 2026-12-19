# research-career-compass

An agent skill for choosing and building a research niche, where a PhD/research proposal, strong-startup demand and course choices point the same way. It loads a shared notes hub (canonical memory, e.g. Notion), runs a short intake, translates field-level interests into concrete **method × domain × constraint** niches, screens them, researches the best two from six angles (research frontier; labs, supervisors and funding; startups, roles and pay; routes, mobility and deadlines; courses; proof project and networking), scores them on a weighted rubric the user confirms, and writes a decision memo back to the hub: niche in one sentence, why now, PhD angle, industry angle, course take/skip/self-study, a 90-day proof project, risks and kill criteria, and at most 3 open questions.

It's agent-agnostic: it uses whatever search, fetch, subagent and notes tools the running agent has, with sequential and paste-ready fallbacks. Sister skill of [role-zero-to-hero](https://github.com/knhdixh/role-zero-to-hero).

## Install

Clone once, then make it visible to each agent you use. Paths below are from each tool's docs; check them against your installed version.

```bash
git clone https://github.com/knhdixh/research-career-compass.git ~/.agents/skills/research-career-compass
```

| Agent | Where it looks for skills | Invoke |
|---|---|---|
| **Codex CLI** | `~/.agents/skills/` (user) and `.agents/skills/` in a repo ([Codex skills guide](https://aftergradient.com/guides/codex-skills)) | `$research-career-compass`, or describe the task |
| **Claude Code** | `~/.claude/skills/` (user) and `.claude/skills/` in a project. Link it: `ln -s ~/.agents/skills/research-career-compass ~/.claude/skills/` | `/research-career-compass`, or describe the task |
| **OpenCode** (e.g. Muse models run through it) | `~/.config/opencode/skills/`, and for compatibility `~/.claude/skills/` and `~/.agents/skills/` ([OpenCode skills docs](https://opencode.ai/docs/en/skills)) | describe the task; the agent loads the skill by name |

Other agents: point them at `SKILL.md` and say "follow this skill".

## Set up your profile

Copy `references/profile-template.md` to `~/.config/research-career-compass/profile.md` (or `profile.local.md` here, which is git-ignored) and fill in your hub URLs, agent signatures and criteria weights. **This repo is public: never commit a filled profile**, credentials, passport/visa details or private data about other people.

For Notion write-back the agent needs a Notion connector/MCP or an integration token configured in that agent. Without one, it asks for an export at intake and gives paste-ready Markdown at the end.

## Layout

| Path | What it is |
|---|---|
| `SKILL.md` | The coordinator workflow |
| `references/profile-template.md` | User profile: hub pointers, agent signatures, weights, optional private archive |
| `references/angles.md` | The screen pass and the six deep research angles |
| `references/researcher.md` | Brief each researcher reads: how to search, judge sources, format notes |
| `references/scoring.md` | Weighted niche rubric (10 criteria, 1–5) |
| `references/memo-template.md` | Memo sections and where each goes in the hub |
| `references/quality-checklist.md` | Review run before delivery |
