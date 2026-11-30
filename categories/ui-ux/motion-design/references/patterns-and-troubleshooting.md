## Common Patterns

### Button Press (Playful)
1. **Anticipation**: Scale to 0.97 (50ms, ease-out)
2. **Squash**: Scale to [1.04, 0.96] (100ms, ease-in)
3. **Follow through**: Overshoots to 1.02, settles to 1.0 (spring, 200ms)
4. **Secondary**: Shadow shrinks during press, icon shifts down 2px (~150ms press + 200ms settle)

### Card Entrance (Premium)
1. **Start**: 20px below target, opacity 0 | **Path**: slight curve (10px X offset at midpoint)
2. **Easing**: ease-out-cubic deceleration | **Follow through**: shadow arrives 50ms after card
3. **Secondary**: Content fades in 100ms after card lands | **Staging**: other cards dim to 80%

### Success State (Playful) & Error Shake (Corporate)
- **Success (300-400ms)**: Scale pop (`ease-out-back`) + checkmark draw + subtle particle burst + green fill.
- **Error Shake (300-400ms)**: Position oscillates 2-3 times (±10-15px horizontal), `ease-in-out`, red tint, **0% overshoot**.

---

## Choreography, Emotion & Weight

- **Coordinated entry**: Lead with hero, same entry direction, counter-motion (ambient moves opposite at 20-30% speed).
- **1/3 Rules**: No motion > 1/3 screen without keyframe change; with 3+ elements, <= 1/3 in active motion simultaneously.
- **Stagger budgets** (total stagger MUST stay `<500ms`): Micro cascade `20-40ms` (`<200ms`), Standard `50-100ms` (`<400ms`), Wave `30-60ms` (`<500ms`), Dramatic `100-200ms` (`<600ms`).

| Emotion | Character | Path | Easing | Duration |
|---------|-----------|------|--------|----------|
| Joy | Bouncy, arcs | Curved, upward | ease-out-back | 200-400ms |
| Calm | Smooth, flowing | Gentle curves | sine ease-in-out | 500-1000ms |
| Urgency | Sharp, fast | Straight lines | ease-out | 100-200ms |
| Sadness | Slow, downward | Drooping curves | cubic ease-in-out | 600-1200ms |
| Surprise | Sudden, expanding | Radial outward | ease-out-expo | 150-300ms |
| Elegance | Slow, controlled | Long arcs | (0.4,0,0.2,1) | 400-700ms |
| Playfulness | Bouncy, irregular | Arcs, squiggly | ease-out-back | 200-350ms |

| Weight | Examples | Duration | Overshoot | Easing |
|--------|----------|----------|-----------|--------|
| Heavy | Modals, overlays | 300-500ms | 0% | Gentle, high damping |
| Medium | Cards, panels | 200-350ms | 3-5% | Moderate |
| Light | Tooltips, badges, icons | 80-200ms | 5-15% | Responsive |

---

## Quality Rules & Troubleshooting

### CRITICAL — never break
1. **Never linear for spatial movement** (linear only for spinners/progress bars)
2. **Never opacity-only** for important state changes — combine with position or scale
3. **Never exceed 1/3 screen** without intermediate keyframe
4. **Always three motion layers** — primary + secondary + ambient

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Looks robotic | Linear easing or no arcs | Add easing curves + arc paths |
| Feels too slow | Duration too long for element | Check duration table, use ease-out |
| Feels cheap/flat | Missing secondary + ambient | Add shadow motion + background life |
| Too distracting | Too many elements moving | Apply 1/3 rule, reduce amplitude |
| No personality | Generic easing everywhere | Apply personality archetype consistently |
