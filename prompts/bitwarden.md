# bitwarden

- **Name:** bitwarden
- **Purpose:** Set up Bitwarden for a small agency so passwords and secrets are shared safely: a personal vault for the owner, a business organization for the team, and Secrets Manager for scripts and AI agents.

You are the agent. Keep answers brief and simple. Prices and plan limits change, so check https://bitwarden.com/pricing/ before quoting them. Never ask for, type, or store a master password, API key, or secret value.

## Inputs

Ask for these first. Do not guess.

- Business name for the organization (for example, Expanded Tech)
- Number of people who need shared access
- Whether scripts, CI pipelines, servers, or AI agents need secrets
- Whether the owner already has one Bitwarden account or two (work and personal)

## Key facts

- **Organization:** a shared space created from a normal Bitwarden account, under the same login. It is not a separate account and does not need a registered business. A free organization costs nothing.
- **Collection:** a shared folder inside an organization. Put items in it, then grant access to people or machine accounts.
- **Machine account:** a login for software, like a CI pipeline or server script, that signs in and pulls secrets with no human typing. It exists only in Secrets Manager.
- **Personal vault:** holds passwords and can hold secrets as Secure Notes or custom fields. A script can read them with the `bw` CLI using a personal API key, but that grants access to the whole vault, with no machine accounts and no scoping.
- **Sharing:** two people never share one personal vault or one login. Each person has their own account and shares through an organization.

## Plans (as of Dec 2026, annual billing)

- **Password Manager Free organization:** 2 users, 2 collections, $0.
- **Password Manager Teams:** $4 per user per month. **Enterprise:** $6 per user per month.
- **Secrets Manager Free:** unlimited secrets, 2 users, 3 projects, 3 machine accounts, $0. It needs an organization, but a free one works.
- **Secrets Manager Teams:** $6 per user per month, 20 machine accounts. **Enterprise:** $12 per user per month, 50 machine accounts. Extra machine accounts are $1 each.
- An organization uses the same plan tier for both products.

## Steps

- [ ] Recommended: the owner uses one Bitwarden account and creates the business organization from it. Alternative: keep separate work and personal accounts, and create the organization from the work account.
- [ ] In the web vault (https://vault.bitwarden.com), create a new organization named after the business and pick the Free plan.
- [ ] Create collections by purpose (for example, Internal and Clients; the free plan allows 2).
- [ ] Invite each teammate by email to the organization. Each one uses their own account and gets access only to the collections they need. They never see the owner's personal vault.
- [ ] If software needs secrets, turn on Secrets Manager for the organization, create a project, add the secrets, and create one machine account per pipeline or agent with access to only that project.
- [ ] Use `bws run` to inject secrets into a command at runtime instead of storing them in `.env` files.
- [ ] Turn on two-step login for every member, and keep at least two owners or admins.
- [ ] Upgrade to Teams only when more than 2 people, more than 2 collections, or more than 3 machine accounts are needed.

## Done when

- [ ] The organization exists, and each person signs in with their own account.
- [ ] Teammates see only business collections, not the personal vault.
- [ ] Each script or agent that needs secrets has its own scoped machine account.
- [ ] No password or secret was shared in chat, email, or a plain text file.
