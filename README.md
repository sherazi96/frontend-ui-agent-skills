# Typography Agent Skill

A reusable Cursor Agent Skill for clear, consistent, accessible typography in frontend projects.

## Install
1. Copy the `typography` folder into your project's `.cursor/skills/` directory.
2. Keep the `SKILL.md` file and `references/` folder together.
3. Open Cursor and ask the Agent to use the typography skill. If your Cursor version supports it, invoke it by name with `/typography`.

Expected structure:

```text
.cursor/
└── skills/
    └── typography/
        ├── SKILL.md
        └── references/
            ├── typography-hierarchy.md
            ├── font-family-and-weight.md
            ├── typography-spacing.md
            ├── text-width-and-alignment.md
            ├── text-colors-and-contrast.md
            └── responsive-typography.md
```

## Example prompt
"Use the typography skill to review this page. Reuse the existing design system, identify hierarchy and readability issues, and make focused improvements without changing the overall visual direction."

Always inspect the target project and verify the result at multiple viewport sizes.

## License

MIT — see [LICENSE](LICENSE).
