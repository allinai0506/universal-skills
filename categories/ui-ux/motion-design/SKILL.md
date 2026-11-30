---
name: motion-design
description: "Apply UI motion design principles (timing, easing, choreography) for animations, transitions, micro-interactions, loading states, and scroll effects across CSS, Framer Motion, GSAP, or Lottie."
license: MIT
metadata:
  author: LottieFiles
  version: "2026.11.30-2"
  synced-at: "2026-11-30T08:41:13"
---

# Motion Design Skill

## When to Apply

- Creating UI animations (buttons, cards, modals, page transitions), micro-interactions, or loading/success/error states
- Animating illustrations, scroll-triggered effects, or multi-element choreography

**Decision tree:**
1. Functional purpose (feedback, guidance)? → Timing rules for responsiveness
2. Brand personality? → Motion Personality archetypes
3. Story or attention guidance? → Disney principles + choreography
4. Complex multi-element scene? → 1/3 Rule + stagger patterns

## Quick Reference: 8-Step Checklist

1. **Emotional target?** — joy, calm, urgency, elegance
2. **Motion Personality?** — Playful, Premium, Corporate, Energetic
3. **Primary property?** — position, scale, rotation, opacity
4. **Duration?** — see duration table
5. **Easing family?** — entrance=decelerate (`ease-out`), exit=accelerate (`ease-in`)
6. **Hero element?** — apply staging principles
7. **Secondary + ambient layers?** — add richness
8. **1/3 rules?** — motion distance, simultaneous elements

## Three Pillars (CRITICAL)

| Pillar | Question | Drives |
|--------|----------|--------|
| **Emotional Intent** | What should the viewer FEEL? | Easing, timing, amplitude |
| **Visual Narrative** | What's the micro-story? | Setup → Action → Resolution |
| **Motion Craft** | How do we make it believable? | Physics, secondary motion, paths |

**Three motion layers**: **Primary** (main action) + **Secondary** (shadows, icon shifts) + **Ambient** (gradients, subtle pulses).

## References

- **Personality, Property Selection, Duration & Easing Tables**: [references/timing-and-easing.md](references/timing-and-easing.md)
- **Common Patterns, Choreography, Emotion Map, Quality Rules & Troubleshooting**: [references/patterns-and-troubleshooting.md](references/patterns-and-troubleshooting.md)
- **Existing Deep Dives**: `director/` (`core-philosophy.md`, `choreography.md`, `emotion-mapping.md`, `motion-personality.md`), `reference/` (`timing-easing-tables.md`, `property-selection.md`, `quality-checklist.md`, `troubleshooting.md`), `patterns/` (`entrance-exit.md`, `state-feedback.md`, `ambient-continuous.md`, `multi-element.md`)
