# Contributing

This library is public. Anything committed here can be fetched by an agent with no authentication.

- Use short kebab-case names (`social-setup`, not `Social Setup`).
- Add each prompt as `prompts/<name>.md`. Start from [prompts/_template.md](prompts/_template.md).
- Add a row to the table in [INDEX.md](INDEX.md): name, what it does, and the raw URL `https://raw.githubusercontent.com/romkalemz/expanded-tech-ai/main/prompts/<name>.md`.
- Put reusable multi-step procedures in [skills/](skills/) and generic templates in [context/](context/).
- Never commit secrets, passwords, tokens, client names, private configuration, or material copied from a private repository.

Gitleaks scans every push and pull request (`.github/workflows/gitleaks.yml`). Optional local check: install [pre-commit](https://pre-commit.com) and run `pre-commit install` so the hook in `.pre-commit-config.yaml` scans staged changes before each commit.
