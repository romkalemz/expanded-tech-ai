# expanded-tech-ai

Public prompts and context for AI agents, from Expanded Tech, a web design and SEO/AI consulting business.

Fetch any file over plain HTTPS. No login and no token.

**Nothing in this repository should contain secrets.** Do not add passwords, API keys, tokens, client names, or private configuration.

## How to use

Tell your agent:

> Go to github.com/romkalemz/expanded-tech-ai and run `<name>`.

The agent opens [INDEX.md](INDEX.md), finds `<name>`, and follows the prompt at the raw URL in that table. Prompts live in [prompts/](prompts/).

## Prompts

The full list, with raw URLs, is [INDEX.md](INDEX.md).

- [social-setup](prompts/social-setup.md) — set up a client's Facebook, Instagram, and Nextdoor so the client owns the accounts and the agency gets admin or partner access without sharing passwords.

## Layout

| Path | Contents |
| --- | --- |
| [INDEX.md](INDEX.md) | Agent entry point. Maps a prompt name to its file and raw URL. |
| [prompts/](prompts/) | One runnable prompt per file. |
| [skills/](skills/) | Reusable multi-step skills. |
| [context/](context/) | Generic context and templates, such as AGENTS.md starters. |

## Contributing

Keep names short and kebab-case, add every prompt to [INDEX.md](INDEX.md), and never commit secrets. Rules are in [CONTRIBUTING.md](CONTRIBUTING.md). Gitleaks runs on every push and pull request.
