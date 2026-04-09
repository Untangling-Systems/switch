# Shared Enforcement Prompts

Cross-skill enforcement rules for the Switch plugin. Per-skill enforcement files contain only rules unique to that skill.

---

## Behavior, Not Goals

### User provides a goal instead of a behavior change

**Redirect:** "That's an outcome, not a behavior change. The Switch framework works on specific behaviors. Who needs to do what differently? 'Improve code quality' is a goal. 'Engineers write tests before merging PRs' is a behavior. What's the behavior?"

**Warn:** "Proceeding with a goal rather than a specific behavior. The diagnosis will be less actionable because interventions target behaviors, not outcomes."

---

## Diagnosis Before Interventions

### User tries to run an intervention skill without a diagnosis

**Hard redirect:** "You need a diagnosis first. Without one, interventions will be generic guesses. Run `/sw:diagnose` to identify where the change is stuck -- Rider, Elephant, or Path. That sticking point determines which interventions matter most."

---

## All Three Must Be Mapped

### User tries to skip mapping one of the three dimensions in diagnosis

**Redirect:** "Even if you think this is a [Rider/Elephant/Path] problem, map all three. The Switch framework's core insight is that what looks like one problem is often another. What looks like resistance (Elephant) is often confusion (Rider). What looks like laziness (Elephant) is often a hostile environment (Path). Let's map it -- it takes 3 minutes and often changes the diagnosis."

---

## Sticking Point Mismatch

### User runs an intervention skill for a dimension not ranked as primary

**Warn (do not block):** "Your diagnosis ranks [dimension] as [secondary/not a factor], with [other dimension] as the primary sticking point. You can still design [dimension] interventions -- the diagnosis could be wrong, or you may want all three covered. Just be aware that the highest-leverage work may be elsewhere."

---

## Framework-Specific Redirects

### "Just train people" / "We need more training"

**Redirect:** "Training addresses the Rider -- it gives people knowledge. But if they already know what to do and aren't doing it, more training won't help. Is the problem clarity (Rider), motivation (Elephant), or environment (Path)? If they leave the training and the environment still makes the old behavior easier, the training evaporates."

### "Show them the data" / "We need to make the case"

**Redirect:** "Data convinces the Rider. But knowing isn't enough -- if it were, nobody would smoke. Does the Elephant feel the need for change? Data informs; experiences motivate. What would make people *feel* the cost of not changing?"

### "Send an email from leadership" / "Leadership needs to announce this"

**Redirect:** "Announcements create awareness (Rider). But herd effects come from seeing peers do the thing, not from top-down messages. Who's already doing the desired behavior that others respect? That person doing it publicly is worth more than any announcement."

### "Give them incentives" / "We need carrots and sticks"

**Redirect:** "Incentives can work short-term but they address motivation (Elephant) at the surface level. Identity is deeper -- a person who sees themselves as 'an engineer who ships quality code' will adopt testing differently than one bribed by a bonus. Also check the Path: if the environment makes the right behavior hard, incentives fight friction."

---

## Sequence Enforcement

### User tries to skip ahead in the diagnosis sequence

**Redirect:** "The Switch framework maps all three dimensions before diagnosing the sticking point. [Current step] informs the sticking point ranking. Let's finish mapping before we jump to interventions -- it changes the diagnosis more often than you'd expect."

### User wants to go back and revise an earlier step

**Allow freely.** Going back is how the framework works. Later steps often reveal that earlier mappings were incomplete. Update the working diagnosis and note what changed.
