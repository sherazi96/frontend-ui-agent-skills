---
name: typography
description: Apply consistent, readable, accessible typography to frontend interfaces. Use when creating or reviewing text styles, type scales, headings, body copy, labels, responsive typography, or design tokens in HTML, CSS, and React projects.
license: MIT
metadata:
  author: Syed Bilal Ahmed Shah
---

# Typography Agent Skill

Use this skill when implementing or reviewing typography in a frontend interface.

## Goals
- Establish clear typographic hierarchy.
- Improve readability across screen sizes.
- Keep font families, weights, sizes, spacing, and colors consistent.
- Respect accessibility, especially text contrast and readable sizing.
- Fit the existing project's design system instead of introducing unnecessary styles.

## Workflow
1. Inspect the project for design tokens, CSS variables, theme files, global styles, component styles, and font loading.
2. Identify content roles: page title, section heading, subsection heading, body, supporting text, labels, and captions.
3. Reuse existing typography tokens and font families where possible.
4. Define a small, consistent type scale. Use semantic HTML headings according to content structure.
5. Set line height and text width for comfortable reading.
6. Use weight and color to reinforce hierarchy; do not rely on color alone.
7. Make typography responsive and test narrow and wide viewports.
8. Check contrast, zoom behavior, wrapping, truncation, and longer strings.
9. Summarize changes and note assumptions or accessibility concerns.

## Implementation principles
- Prefer a limited set of font families and purposeful weights.
- Use CSS custom properties/design tokens for repeated values.
- Use `rem` for scalable font sizing where appropriate.
- Use `clamp()` for fluid sizing with sensible minimum and maximum values.
- Keep body text readable and line height comfortable for the chosen font.
- Set a reasonable `max-width` on long-form text.
- Use left alignment for most long-form text in left-to-right languages.
- Keep muted text readable; never make essential information too faint.
- Preserve visible focus indicators and readable interactive labels.
- Check the effect of global changes across the application.

## Example tokens
Adapt these to the project's visual language:

```css
:root {
  --font-sans: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --leading-tight: 1.15;
  --leading-normal: 1.5;
  --leading-relaxed: 1.65;
}
```

## Responsive example
```css
.page-title {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.1;
  letter-spacing: -0.03em;
}
.prose {
  max-width: 65ch;
  font-size: var(--text-base, 1rem);
  line-height: 1.65;
}
```

## Review checklist
- Is there one clear page-level heading?
- Are heading levels ordered logically?
- Can users distinguish headings, body, and supporting text?
- Are font family and weight choices consistent?
- Are paragraphs a comfortable width?
- Is line height appropriate?
- Does text remain readable on small screens and at browser zoom?
- Is contrast sufficient?
- Are labels, errors, placeholders, and disabled states legible?
- Do long words, URLs, and translated strings wrap safely?

Use the focused guides in `references/` for hierarchy, font choices, spacing, width/alignment, contrast, and responsive behavior. Follow existing project conventions when they differ from examples.
