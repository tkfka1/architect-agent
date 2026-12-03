# Contributing

The prompt is the product. Treat prompt changes like code changes.

## Changing a prompt or template
1. Change one thing per pull request.
2. Run the agent on every case in `examples/` before and after. Compare the output with that case's `expected.md` checklist.
3. In the pull request, list which checklist items improved, regressed or stayed the same.
4. Keep `prompts/` tool-neutral. Tool-specific settings belong in `adapters/<tool>/`.

## Adding an example
Add `examples/<name>/input.md` and `expected.md` (a checklist of observable properties, not exact text).

## Adding an adapter
Create `adapters/<tool>/` with the config and a short README. Do not copy prompt text into it; reference `prompts/`.

## UI
`ui/` follows the [hkaiservice](https://github.com/tkfka1/hkaiservice) design system. Do not add raw colors or a framework.

## Security
No secrets, personal data or private repository content in examples or issues.
