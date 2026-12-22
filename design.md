# Design: Graphos Holdings

The locked system. Every Hallmark run reads this first and pages share it. Change it on purpose; the file is the rule.

## System
- Genre: editorial
- Shape of the first page: Manifesto (the privacy page is a Long Document)
- Theme: Ink, with the accent taken from the company logo
- Axes: light/grotesk-sans/cool · posture: restrained

## Tokens
`assets/tokens.css` is the source of truth. The roles:
```css
:root {
  --color-paper: oklch(99.5% 0.003 100);  --color-paper-2: oklch(97% 0.004 100);  --color-paper-3: oklch(94% 0.006 100);
  --color-ink: oklch(16% 0 0);  --color-ink-2: oklch(28% 0 0);  --color-muted: oklch(44% 0 0);  --color-rule: oklch(89% 0.004 100);
  --color-accent: oklch(52.8% 0.103 252);  --color-accent-ink: oklch(99.5% 0.003 100);  --color-focus: oklch(52.8% 0.103 252);
  --font-display: "Epilogue", ui-sans-serif, system-ui, sans-serif;  --font-body: var(--font-display);
  --radius-card: 12px;  --radius-pill: 999px;  --rule-hair: 1px;  --shadow-card: 0 20px 40px oklch(20% 0 0 / 0.16);
}
```
The spacing scale, the type scale, the easings and the durations are the scaffold's and live in `assets/tokens.css`.

## Controls
- Primary: ink fill, paper text · 10px radius · 48px tall
- Secondary: an underlined text link at weight 600

## Motion
- Character: still; nothing moves but state (a link underline, the button press); under reduced motion everything ends at once.

## Exports
`assets/tokens.css` in this project. Tailwind, DTCG or shadcn blocks are added here on request.
