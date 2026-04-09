# Change Diagnosis Template

Use this template when writing the diagnosis to `docs/switch/current-diagnosis.md`.

```markdown
---
type: change-diagnosis
tags: []
sticking-point: rider | elephant | path
confidence: medium
created: YYYY-MM-DD
source: [session description]
last-updated: YYYY-MM-DD
---

# Change Diagnosis -- [Change Description]

## 1. The Change

**Current behavior:** [What people do now]
**Desired behavior:** [What you want them to do instead]
**Who needs to change:** [Specific group]
**Why it matters:** [Consequence of not changing]
**Time horizon:** [When this needs to happen]

## 2. Bright Spots

Where is this change already happening?

| Bright Spot | What's Different | Potential Replicable Practice |
|-------------|-----------------|------------------------------|
| [Person/team/situation] | [What's unique about their context] | [What they do that others could adopt] |

## 3. Rider (Rational Mind)

**Clarity level:** [clear / partially clear / unclear]

**Evidence:**
- [What people say/do that reveals Rider state]

**Key Rider problems:**
- [ ] Lack of clarity -- don't know the specific behaviors
- [ ] Decision paralysis -- too many options
- [ ] Analysis paralysis -- overanalyzing instead of acting

**Details:** [Specific description of Rider issues]

## 4. Elephant (Emotional Mind)

**Motivation level:** [motivated / ambivalent / resistant]

**Evidence:**
- [Emotional responses observed]

**Key Elephant problems:**
- [ ] No emotional connection -- understand but don't feel it
- [ ] Change feels too big -- overwhelmed
- [ ] Identity threat -- conflicts with self-image

**Details:** [Specific description of Elephant issues]

## 5. Path (Environment)

**Environment support:** [supporting / neutral / fighting]

**Evidence:**
- [Environmental factors observed]

**Key Path problems:**
- [ ] Environment fights the change -- defaults wrong
- [ ] No supporting habits -- no triggers/routines
- [ ] Social pressure against -- peers not doing it

**Details:** [Specific description of Path issues]

## 6. Sticking Point

**Primary:** [Rider / Elephant / Path] -- [reasoning]
**Secondary:** [Rider / Elephant / Path] -- [reasoning]
**Not a major factor:** [Rider / Elephant / Path] -- [reasoning]

**Recommended intervention sequence:**
1. Start with [primary sticking point] interventions
2. Then address [secondary]
3. [Third] will likely resolve itself or need minor attention

## Skip Flags

[If any steps were skipped]
- None

## Learnings

[Added by /sw:compound after the diagnosis session]
```

## Field Notes

- All three (Rider, Elephant, Path) must be mapped. "Not a major factor" is fine; "not assessed" is not.
- The sticking point ranking drives the recommended intervention sequence and is read by `/sw:intervene` to determine priority order.
- Bright spots must include at least one entry. If truly none exist, note why and flag that this change may be harder because there's no proof of concept.
- The diagnosis should feel uncomfortable. If the user isn't confronting something they've been avoiding, it's probably not specific enough.
