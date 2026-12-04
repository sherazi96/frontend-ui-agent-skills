# Responsive typography

- Test narrow mobile, tablet, and wide desktop viewports.
- Use fluid sizing selectively with `clamp()` and sensible bounds.
- Allow headings to wrap naturally; avoid fixed heights that clip text.
- Check long words, URLs, user-generated content, and translated strings.
- Do not shrink body text excessively to fit a layout.
- Verify readability at browser zoom and with larger text settings.

Example:

```css
.page-title {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.1;
}
.body-copy {
  font-size: clamp(1rem, 0.4vw + 0.95rem, 1.125rem);
  line-height: 1.6;
}
```

Treat these values as starting points and adapt them to the typeface and design system.
