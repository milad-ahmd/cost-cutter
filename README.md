> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/cost-cutter)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/cost-cutter/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 💸 cost-cutter

**Cut cloud, SaaS and LLM API bills with dollar estimates, effort, risk and exact fixes. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/cost-cutter)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/cost-cutter?style=social)](https://github.com/milad-ahmd/cost-cutter)
![Category](https://img.shields.io/badge/category-DevOps-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/cost-cutter/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- cost-cutter
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/cost-cutter /tmp/cost-cutter
mkdir -p ~/.claude/skills && cp -r /tmp/cost-cutter/skills/cost-cutter ~/.claude/skills/
```

**Per project:** copy `skills/cost-cutter` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/cost-cutter/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Why is our AWS bill so high?
Cut our OpenAI API costs
```

The full workflow, rules and output format are in [`SKILL.md`](skills/cost-cutter/SKILL.md).

## 🔎 Sample output

`read_bill.py` is plain Python 3 with no dependencies, only reads the export and never connects to a cloud account. Real output on Microsoft's public Azure FOCUS sample export (`EA-Cost-FOCUS_1.0.csv` in microsoft/finops-toolkit, 135,272 rows):

```text
$ python3 read_bill.py focus.csv --top 5

Bill in USD: 135272 rows, 2024-06-01 to 2024-06-19, Microsoft
  Billed Cost (invoice)       35,445.86
  Effective Cost (amortized)  36,040.60   gap -594.74
  Usage and purchases         35,445.86   ranked by BilledCost

Services (share of usage and purchases)
       20,730.48   58%  Microsoft · Microsoft.Fabric
        3,288.60    9%  Microsoft · Virtual Machines
        3,170.27    9%  Microsoft · Azure SQL Database
        1,972.11    6%  Microsoft · Azure App Service
        1,406.05    4%  Microsoft · SQL Database

Service categories (share of usage and purchases)
       20,730.62   58%  Analytics
        4,292.08   12%  Compute
        3,372.88   10%  Databases
        2,160.81    6%  Other
        2,046.83    6%  Web
…
```

It goes on to list sub accounts, regions, resources, charge categories, months (comparing only complete ones), untagged spend and unused commitments. On this 204 MB file it took 2.6 s and 14 MB of memory, and every total matched sqlite3 over the same CSV.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
