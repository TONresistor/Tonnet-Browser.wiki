# Contributing

Tonnet Browser is open source, MIT licensed. Contributions welcome.

## Ways to help

- **Report bugs**: [GitHub Issues](https://github.com/TONresistor/Tonnet-Browser/issues) — include OS, version, repro steps
- **Triage**: reproduce open issues, add details, suggest fixes
- **Code**: pick an issue labeled `good first issue` or `help wanted`
- **Docs**: wiki pages, README, in-code comments
- **Translations**: 10 locales in `src/renderer/src/locales/` — edit JSON files

## Development setup

See [Building from Source](Building) for prerequisites and dev commands.

## Pull request workflow

1. Fork + clone + branch from `main`
2. Make changes, keep the scope tight (one feature / fix per PR)
3. Run `npm run validate` (type-check + lint + format:check + tests) — must pass
4. Commit using conventional format: `type(scope): subject`
5. Push + open PR against `main`
6. Link related issue(s) in the PR description

## Commit conventions

| Type | Use for |
|------|---------|
| `feat` | New user-facing feature |
| `fix` | Bug fix |
| `refactor` | Code change without behavior change |
| `docs` | Documentation only |
| `chore` | Build / tooling / deps |
| `ci` | CI / workflow changes |

Examples:

```
feat(wallet): add multi-wallet switching
fix(proxy): restart on CPU count change
chore: bump electron to 42
```

Keep the subject under 70 chars. Body only if the WHY is not obvious.

## Code style

- TypeScript strict
- ESLint + Prettier enforced via lint-staged (pre-commit hook)
- No comments explaining WHAT (names do that). Comments explain WHY (invariants, workarounds, non-obvious constraints).
- Prefer editing existing files; avoid speculative abstraction

## Tests

- Vitest. Run the full suite: `npx vitest run`
- Keep the baseline green. Add tests for new logic, not for glue code.
- Integration tests hit real subprocesses where applicable; avoid mocking at the module boundary.

## Security

Security bugs go via [private security advisory](https://github.com/TONresistor/Tonnet-Browser/security/advisories/new). Do not open public issues for exploitable vulnerabilities.

## Governance

Maintainer: [TONresistor](https://github.com/TONresistor) / [Digital Resistance](https://resistance.dog). Significant architectural changes are discussed in issues before implementation.
