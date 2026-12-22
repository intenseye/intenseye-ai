# Intenseye for Claude

Intenseye safety data and workflows inside Claude. The plugin adds the Intenseye connector and four skills for EHS supervisors and managers, shift leaders and plant managers.

What it does, how to install it and what data it uses: [plugins/intenseye-ai/README.md](plugins/intenseye-ai/README.md).

## For developers

- **Plugin:** `plugins/intenseye-ai`. Its README is what users read, and the directory listing shows it.
  - Skills: `skills/*/SKILL.md`
  - Connector: `.mcp.json`
- **Run the evals.** They use mock Intenseye data, so no sign-in is needed. Git ignores the generated files, so they never ship with the plugin.
  1. Generate them: `python3 scripts/gen_evals.py plugins/intenseye-ai scripts/tools-list.json`
  2. Run them: `claude plugin eval plugins/intenseye-ai --runs 1 --ablation none`
- **Change the evals in `scripts/gen_evals.py`,** not in the generated files. It builds every case and mock from one made-up dataset.
  - `scripts/tools-list.json` holds the Intenseye MCP server's definitions of the mocked tools, so they carry their real schemas. Refresh it when those tools change.
  - Don't adopt mock recordings into `evals/mocks/.replay/`: the generator changes the data, and a recording would replay an old answer.
- **Validate:** `claude plugin validate .`. The claude.ai upload is stricter: it also rejects angle brackets (XML tags) in a skill's description.
