# Writing Review Comments & Handling Pushback

## 4. Writing Review Comments

### 4.1 Core Rules

1. **Be kind.** Be courteous and respectful at all times.
2. **Comment on the code, not the author.**
   - Bad: "Why did **you** use threads here?"
   - Good: "The concurrency model here adds complexity without measurable performance benefit."
3. **Explain your reasoning.** Help the author understand WHY — what best practice, what code health concern.
4. **Comment on good things too.** Tell the author when they did something well. This is "sometimes even more valuable than pointing out mistakes."

### 4.2 Severity Labels

Use these standardized prefixes to help the author prioritize:

| Label | Meaning | Action expected |
|-------|---------|-----------------|
| *(no prefix)* | Required change | Must address before approval |
| `Nit:` | Minor polish, optional | Author can take or leave it |
| `Optional:` / `Consider:` | Suggestion, not strict | Author should consider |
| `FYI:` | Informational only | No action expected |

**Why labels matter:** Authors often treat ALL comments as blocking. Labels remove ambiguity. `Nit:` lets you suggest improvements without blocking progress. `FYI:` shares knowledge without requiring action.

### 4.3 Balance Guidance and Direction

- **Default:** Point out the problem and let the author solve it. This teaches skills and often produces better solutions.
- **Sometimes:** Direct instructions, suggestions, or code snippets are more helpful. Use judgment.
- **Primary goal:** Get the best CL possible.
- **Secondary goal:** Improve the developer's skills over time.

### 4.4 Accepting Explanations

If the author explains something you didn't understand in the code:
- **The answer should usually be to rewrite the code more clearly.**
- If the code is inherently complex (e.g., a regex), a code comment explaining WHY is appropriate.
- An explanation only in the review tool doesn't help future readers of the code.

---

## 5. Handling Pushback

### 5.1 Consider You Might Be Wrong

The author is often closer to the code and may have better insight. Ask: "Does their argument make sense from a code health perspective?" If yes, acknowledge they're right and drop the issue.

### 5.2 When You're Right

Further explain your reasoning. Show that you understand their reply but offer additional evidence. "Improving code health tends to happen in small steps." If your suggestion improves code health and the improvement justifies the effort, continue advocating.

Remain polite. Convey that you hear them but simply don't agree.

### 5.3 The "Clean It Up Later" Trap

When the author promises to clean something up later: **this almost never happens.** The later CL gets lost in the press of other work. Insist on cleanup now unless:

- The cleanup is truly independent and the author commits to submitting it immediately
- It's an emergency

If surrounding problems can't be fixed now: file a bug, assign it to the author, add a TODO referencing the bug.

### 5.4 Complaints About Strictness

- "Improving the speed of your code reviews usually causes these complaints to fade away."
- Fast reviews + high standards = sustainable quality. Slow reviews create pressure to cut corners.
- "Sometimes the loudest protesters even become your strongest supporters."
