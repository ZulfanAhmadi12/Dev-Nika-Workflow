**Appeal: Dev-Nika-Workflow 0.4.2**

This plugin is Markdown only: five skills, one read-only subagent, a rules file and three templates. It has no hooks, no MCP servers, no scripts, no binaries and no web addresses outside the `homepage` field of `plugin.json`. The security scan passed.

Over 0.4.1 and 0.4.2 we removed everything we could without changing what the plugin does: the install section and `/plugin` commands in the plugin README, package manager names, install commands and environment-variable examples in the config template, the hook name used as an example, shell commands written as code blocks, a file-path example that looked like a web address, and a mention of adding servers. Install steps are now only in the top-level README.

The remaining matches are needed for the plugin to work. Most of them are safety rules.

1. **`.claude/workflow.md`** (plugin `README.md` and the skills). This is the plugin's own per-project config file, which each role reads first: risk tiers, commands, branches, forbidden actions and secret paths. It is not a Claude Code settings file, and the plugin never edits Claude Code settings. The README names it so users know the plugin needs it.

2. **`.env`, "credentials", "secret"** (`references/config-interview.md`, `templates/workflow-config.template.md`, `agents/code-scout.md`, `templates/review-template.md`, `skills/implement`). Every one of these is a rule that *forbids* something:
   - never open `.env` files (other than `.env.example`) or secret folders;
   - never copy credentials into a diff, a review or a report.

   Removing them would make the plugin less safe.

3. **`CLAUDE.md`, `AGENTS.md`** (`references/config-interview.md`, `templates/workflow-config.template.md`). These are placeholder examples of the project's own instruction files, which the config interview lists so that each role reads the project's rules. The plugin never writes to them.

4. **`${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PROJECT_DIR}`, `$ARGUMENTS`** (all five `SKILL.md` files). Each skill uses these to read the plugin's own `references/workflow-rules.md` and templates, the project's `.claude/workflow.md` config, and the plan number the user typed. They are Claude Code's own skill variables, not user settings or credentials. Without them the skills cannot find their rules.

5. **`git merge-base`, `git rebase`, `git push`** (`references/workflow-rules.md`, the skills). These mostly describe read-only checks (`git merge-base --is-ancestor`). The remaining mentions are rules that say sessions **never push and never merge code branches**; the user does those steps. A session may fast-forward its own docs-only branch, but nothing else.

6. **"agent", "subagent", "settings"**. These name the plugin's own `code-scout` subagent and the roles it describes. It does not start other AI agents outside Claude Code's own subagent feature, and it does not change Claude Code settings. The lead skill only proposes the next role session as a card containing a single skill command (for example `/dev-nika-workflow:review 019`); its rules say it never starts a session on its own, so the user starts every session.

The plugin's README section "What it runs and sends" states this to users: it reads project files, runs `git` and the project's own lint, test and build commands named in the project config, writes plan and review documents, and never pushes, merges code branches or sends data anywhere.

We ask that 0.4.2 be published as it is. If any specific line still needs to change, please tell us which one and we will fix it.
