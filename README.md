# Intenseye for Claude

Intenseye safety data and workflows inside Claude. The plugin adds the Intenseye connector and four skills for EHS supervisors and managers, shift leaders and plant managers.

What it does, how to install it and what data it uses: [plugins/intenseye-ai/README.md](plugins/intenseye-ai/README.md).

## For developers

- **Plugin:** `plugins/intenseye-ai`. Its README is what users read, and the directory listing shows it.
  - Skills: `skills/*/SKILL.md`
  - Connector: `.mcp.json`
  - Evals: `evals/`
- **Run the evals.** They use mock Intenseye data, so no sign-in is needed: `claude plugin eval plugins/intenseye-ai --runs 1 --ablation none`
- **Change the evals in `scripts/gen_evals.py`,** not in the generated files. It builds every case and mock from one made-up dataset: `python3 scripts/gen_evals.py plugins/intenseye-ai <tools-list.json>`.
  - `evals/mocks/intenseye/_tools.json` is the Intenseye MCP server's `tools/list`, so mocked tools carry their real schemas. Refresh it when the server's tools change.
  - Don't adopt mock recordings into `evals/mocks/.replay/`: the generator changes the data, and a recording would replay an old answer.
- **Validate:** `claude plugin validate .`. The claude.ai upload is stricter: it also rejects angle brackets (XML tags) in a skill's description.
