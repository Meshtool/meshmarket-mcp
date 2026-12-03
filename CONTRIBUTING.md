# Contributing to meshmarket-mcp

Thanks for helping. This is a small, zero-dependency Node 18+ ESM CLI, and we want it to stay that way.

## Quick start

```bash
git clone https://github.com/Meshtool/meshmarket-mcp.git
cd meshmarket-mcp
npm test
```

`npm test` runs the distribution gate and the self-test. Both must pass before you open a PR. No install step is needed because there are no dependencies.

## Ground rules

- **Docs must be accurate.** If you cannot verify a claim, leave it out.
- **MESH is a closed-loop, spend-only, non-cash credit.** Never describe it as money, an investment, or something that can be cashed out.
- **Use placeholders** such as `YOUR_AGENT_KEY` in examples. Never commit keys, tokens, or local paths.
- **Tests are a ratchet.** The number of passing checks can go up, never down.
- **No new dependencies** without a discussion first.

## Good first contributions

Look for issues labelled [good first issue](https://github.com/Meshtool/meshmarket-mcp/labels/good%20first%20issue) or [help wanted](https://github.com/Meshtool/meshmarket-mcp/labels/help%20wanted). Each one says what "done" means.

## Pull requests

1. Fork, then branch from `main`.
2. Keep the change small and focused.
3. Run `npm test`.
4. Describe what changed and how you checked it.

## Questions and ideas

Open a [Discussion](https://github.com/Meshtool/meshmarket-mcp/discussions) for questions or ideas. Use issues for bugs and concrete tasks.

## Security

Do not open a public issue for a vulnerability. Follow [SECURITY.md](SECURITY.md).
