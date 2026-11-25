# Development

Aeon is developed beside the portfolio site, Obel and Rune.

- Install PHP dependencies with Composer and JavaScript dependencies with npm.
- Build assets before testing editor or dashboard changes.
- Run the repository PHP, JavaScript and SCSS checks for affected files.
- Run the integration scripts for contact, SEO, comments and duplicate-content changes.
- From the Portfolio root, use `./scripts/wp aeon flux status` to inspect the configured Flux connection.
- Use `./scripts/wp aeon flux status --prod` to perform a read-only signed handshake against Production.
- Use `./scripts/wp aeon flux pull <local-id> <remote-id>` for guarded remote-to-local pulls; add `--post-type=post|page` or `--fields=fields.title,fields.content` when needed.
- Use tagged releases for production Composer dependencies.

The Portfolio wrapper runs WP-CLI inside Docker, where the private `db` hostname
resolves correctly. A temporary `alias wp='./scripts/wp'` can provide the bare
command spelling while working from the Portfolio root.

See the repository README and AGENTS.md for the current commands and release rules.
