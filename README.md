# Oculix Claude Code Plugins Marketplace

> Official Claude Code marketplace catalog for Oculix developer agent skills.

## Add This Marketplace (Claude Code)

Add the Oculix marketplace catalog to your Claude Code environment:

```text
/plugin marketplace add oculixllc/claude-plugins
```

*(or from your terminal: `claude plugin marketplace add oculixllc/claude-plugins`)*

Once added, install any Oculix plugin with one command:

```text
/plugin install gcp-idle-finder-lite@oculixllc
/plugin install build-right-lite@oculixllc
/plugin install plan-audit-lite@oculixllc
/plugin install job-bible-lite@oculixllc
/plugin install career-coach-lite@oculixllc
```

You can also install directly from GitHub without registering the marketplace:

```text
/plugin install oculixllc/gcp-idle-finder-lite
/plugin install oculixllc/build-right-lite
/plugin install oculixllc/plan-audit-lite
/plugin install oculixllc/job-bible-lite
/plugin install oculixllc/career-coach-lite
```

---

## Install as Google Antigravity Plugins

All Oculix skills are dual-target packaged as native Google Antigravity plugins with `plugin.json`, `skills/<name>/SKILL.md`, and `rules/AGENTS.md`.

### Option A: Global Machine Install (Available Across All Workspaces)
Clone into your Antigravity global plugins directory:

```bash
git clone https://github.com/oculixllc/gcp-idle-finder-lite.git ~/.gemini/config/plugins/gcp-idle-finder-lite
git clone https://github.com/oculixllc/build-right-lite.git ~/.gemini/config/plugins/build-right-lite
git clone https://github.com/oculixllc/plan-audit-lite.git ~/.gemini/config/plugins/plan-audit-lite
git clone https://github.com/oculixllc/job-bible-lite.git ~/.gemini/config/plugins/job-bible-lite
git clone https://github.com/oculixllc/career-coach-lite.git ~/.gemini/config/plugins/career-coach-lite
```

### Option B: Workspace Project Install (Shared with Repository Team)
Add to your project's `.agents/plugins/` directory:

```bash
git submodule add https://github.com/oculixllc/build-right-lite.git .agents/plugins/build-right-lite
```

---

## Available Plugins

| Plugin | Description | Source Repo | Showcase |
| :--- | :--- | :--- | :--- |
| `gcp-idle-finder-lite` | Read-only Google Cloud cost-waste triage | [GitHub](https://github.com/oculixllc/gcp-idle-finder-lite) | [oculix.io](https://oculix.io/skills/gcp-idle-finder/) |
| `build-right-lite` | Offline IaC security and GCP architecture review | [GitHub](https://github.com/oculixllc/build-right-lite) | [oculix.io](https://oculix.io/skills/build-right/) |
| `plan-audit-lite` | 4-point business plan & pitch deck stress tester | [GitHub](https://github.com/oculixllc/plan-audit-lite) | [oculix.io](https://oculix.io/skills/plan-audit/) |
| `job-bible-lite` | Cloud Architect JD decoder & gap analysis | [GitHub](https://github.com/oculixllc/job-bible-lite) | [oculix.io](https://oculix.io/skills/job-bible/) |
| `career-coach-lite` | ATS resume alignment analyzer & interview prep | [GitHub](https://github.com/oculixllc/career-coach-lite) | [oculix.io](https://oculix.io/skills/career-coach/) |

---

## Direct Agent Skills Installation

All Oculix skills are also installable globally across all 77 supported coding agents:

```bash
npx skills add oculixllc/gcp-idle-finder-lite -g -a '*'
npx skills add oculixllc/build-right-lite -g -a '*'
npx skills add oculixllc/plan-audit-lite -g -a '*'
npx skills add oculixllc/job-bible-lite -g -a '*'
npx skills add oculixllc/career-coach-lite -g -a '*'
```

---

## License

Copyright (c) 2026 Oculix LLC. All skills are free for personal and internal business use. See individual repositories for terms.
