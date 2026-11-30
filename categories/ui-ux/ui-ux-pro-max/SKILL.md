---
name: ui-ux-pro-max
version: "2026.11.30-1"
synced-at: "2026-11-30T08:41:13"
description: "UI/UX design intelligence with 50+ styles, 97 palettes, 57 fonts, 99 UX guidelines, 25 charts across 9 stacks. Covers React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui."
---

# UI/UX Pro Max - Design Intelligence

Searchable design database (50+ styles, 97 palettes, 57 font pairings, 99 UX guidelines, 25 chart types across 9 stacks) with priority-based recommendations.

## When to Apply

- Designing new UI components, landing pages, or dashboards
- Choosing color palettes and typography
- Reviewing code for UX or accessibility issues

## Rule Categories by Priority

| Priority | Category | Impact | Domain |
|----------|----------|--------|--------|
| 1 | Accessibility | CRITICAL | `ux` |
| 2 | Touch & Interaction | CRITICAL | `ux` |
| 3 | Performance | HIGH | `ux` |
| 4 | Layout & Responsive | HIGH | `ux` |
| 5 | Typography & Color | MEDIUM | `typography`, `color` |
| 6 | Animation | MEDIUM | `ux` |
| 7 | Style Selection | MEDIUM | `style`, `product` |
| 8 | Charts & Data | LOW | `chart` |

## Core Workflow (Prerequisites: `python3 --version`)

1. **Analyze requirements**: product type, style keywords, industry, stack (default: `html-tailwind`).
2. **Generate Design System (REQUIRED)**:
   ```bash
   python3 skills/ui-ux-pro-max/scripts/search.py "<product_type> <industry> <keywords>" --design-system [-p "Project Name"]
   ```
   Add `--persist` (and `--page "<name>"`) to save `design-system/MASTER.md` + page overrides.
3. **Supplement with domain searches**:
   ```bash
   python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --domain <domain> [-n <max_results>]
   ```
4. **Apply stack guidelines**:
   ```bash
   python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack html-tailwind
   ```

## References

- **Quick Reference & Common Rules** (a11y, touch, performance, layout, icons, light/dark contrast): [references/quick-reference.md](references/quick-reference.md)
- **Domains, Stacks, Persistence & Pre-Delivery Checklist**: [references/workflow-and-checklist.md](references/workflow-and-checklist.md)
