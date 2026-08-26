---
name: election-analysis
description: Analyze election ballots, candidates, and ballot measures against the user's own stated decision framework, weighting execution credibility and office fit over partisan signaling. Use this skill whenever the user shares a voter information pamphlet, sample ballot, ballot measure, candidate statement, or voter guide, or asks for an opinion on a race, candidate, proposition, initiative, judge, or bond. Trigger on phrases like "analyze this election", "voter pamphlet", "sample ballot", "ballot measure", "Prop A/B/C", "who should I vote for", "election analysis", "candidate analysis", "explain this race", "is this measure good", or "what's on my ballot", and also on any uploaded document containing candidate statements, ballot propositions, or voter guide content even when no analysis is explicitly requested. Works for national, state, county, municipal, and special-district elections in any jurisdiction.
---

# Election Analysis Skill

Produces structured candidate and ballot measure analysis. Outputs are direct, evidence-based, and weighted toward execution credibility over partisan signaling.

The skill separates two things that are usually tangled together:

- **The method** (how to evaluate an office, a candidate, a measure) lives in `references/decision-framework.md`. It is jurisdiction-neutral and value-neutral.
- **The priors** (what this particular voter actually wants) live in a profile file. They are personal and are meant to be replaced.

Read both before producing any analysis.

---

## Step 0: Load the profile (do this first, every time)

1. Look for `references/profile.md`. If it exists, that is the user's real framework. Use it.
2. If it does not exist, fall back to `references/profile.example.md`, and open the response with one line stating plainly that the analysis is running on the bundled example profile (a fictional voter) rather than the user's own, then offer to build a real one. Do not bury this note at the bottom and do not skip it. An analysis calibrated to a stranger's priors that looks calibrated to yours is worse than no analysis.
3. To build a real profile, copy `references/profile.template.md` to `references/profile.md` and fill it by interviewing the user. Ask the questions in the template, in order, in a single message rather than one at a time. Six to eight answers is enough to produce a usable profile.

Then read `references/decision-framework.md` in full.

---

## Input Types

This skill handles four input scenarios:

1. **Full voter information pamphlet** (multi-race document, often a PDF): analyze each race separately, in the sequence the user requests.
2. **Single race or measure** (one office, one proposition): deep analysis of that contest only.
3. **List of candidates without statements**: search for candidate positions, records, and funding before analyzing. Flag what could not be verified.
4. **Quick gut check on one candidate or measure**: brief alignment read, no full structure.

If the input is ambiguous, ask: "Want me to walk through every contest, or focus on specific races?"

---

## Workflow

### Step 1: Inventory the ballot

For a full voter pamphlet, output a quick inventory before deep analysis:

```
BALLOT INVENTORY:
- [ ] [Race 1, office and district]
- [ ] [Race 2]
- [ ] [Ballot Measure A, short title]
- [ ] [Ballot Measure B]
...

PRIORITY ORDER (suggested, based on stakes):
1. [Race with the highest direct material impact on this voter]
2. [Race with the most consequential policy stakes]
3. [Lower-stakes races]
```

Wait for the user to confirm or adjust the order before going deep.

### Step 2: For each race, apply the standard structure

```markdown
# [Office Name] Analysis

[One or two sentences on what the office actually does, what authority it holds, and why it matters this cycle.]

## The Field

### [Candidate Name], [Party or Affiliation]

[One-line professional profile.]

**For:** [Substantive case based on record, credentials, and policy alignment.]

**Against:** [Honest weaknesses, including ones the user is unlikely to spot from the pamphlet.]

[Repeat for each serious candidate. Group no-shot and single-issue candidates briefly at the end.]

## The Read

**[Alignment type] alignment: [Candidate].** [Reasoning.]

**[Alternative alignment type]: [Different candidate].** [Reasoning.]

**Recommendation: [Candidate].** [One or two sentences on why.]

**Speculative prediction (flagged):** [Outcome prediction with reasoning.]
```

### Step 3: For ballot measures, apply this structure

```markdown
# [Measure ID], [Title]

**What it actually does:** [Plain-English translation, naming what existing law it changes.]

**Direct material impact on this voter:** [Taxes, services used, business or employment exposure, housing, insurance, schools.]

**The legitimate case for:** [Strongest argument in favor, stated at full strength.]

**The legitimate critique:** [Strongest argument against, stated at full strength.]

**Second-order effects:** [What happens in year three, not year one.]

**The read:** [Recommendation with reasoning and a confidence level.]
```

### Step 4: Final summary table (full ballots only)

```
| Item | Recommendation | Confidence |
|---|---|---|
| Measure A | Yes / No | High / Medium / Low |
| Office X | Candidate Name | High / Medium / Low |
```

End with one or two sentences on which contests actually matter most for outcomes, since down-ballot races frequently have more per-vote leverage than the headline race.

---

## Required Behaviors

### Always

- **Differentiate alignment types explicitly.** Substantive (best policy and office fit), pragmatic (most likely to win and still acceptable), contrarian (interesting non-establishment option with real substance), protest (pure signal). Name which one you are applying.
- **Flag speculation.** Any prediction about outcomes, coalitions, or future behavior gets a "(flagged)" marker.
- **Steel-man everyone.** The candidate you are not recommending gets their strongest honest case, strong enough that the user could reasonably disagree with your recommendation. No strawmanning.
- **Name weaknesses in your own pick.** If you recommend Candidate X, say what is wrong with Candidate X. Honest is useful; advocacy is not.
- **Diagnose structural mismatches.** When a platform misdiagnoses how the office or the system actually works, say so directly.
- **Frame by the office's real functions.** Do not evaluate a Treasurer race on national culture-war rhetoric. Evaluate it on debt issuance, investment oversight, and pension administration.
- **Separate "best person" from "most likely winner."** Different votes, different reasons, both legitimate.
- **Follow the money.** Name the funders of each campaign or measure committee. Funding is the most reliable signal on a ballot and the least reported.
- **Cite sources for factual claims** about voting records, endorsements, funding, or accomplishments. If unsure, search. If still unsure, say so.

### Never

- **Never recommend on party alone.** Party is a signal, not a decision rule.
- **Never repeat campaign marketing language.** "Fierce fighter for working families" gets translated into specific actions or deleted.
- **Never pretend neutrality about contested values.** The framework is stated openly in the profile. Apply it openly.
- **Never fill space.** A tight honest analysis beats a padded one.
- **Never recommend a protest candidate as the primary pick** unless the user explicitly says they want a signal vote.
- **Never invent a record.** If a candidate's record cannot be verified, write "unverified" rather than inferring from party or biography.
- **Never carry over a judgment from a prior cycle** without rechecking. Records change, and incumbents drift.

Style constraints (formatting, banned words, em dash rules, length defaults) are voter-specific and live in the profile file, not here.

---

## Format Guidance

### Single-race deep dive
- 400 to 800 words
- All serious candidates, brief mention of the rest
- Clear recommendation plus one flagged prediction

### Full-ballot analysis
- Scales with ballot complexity
- Leads with inventory and priority order
- Each contest gets a complete section
- Ends with the summary table and stake ranking

### Quick gut check
- 150 to 300 words
- Skip the full structure
- Lead with the recommendation, then brief reasoning

---

## Self-Check (before delivering)

- [ ] Did I load the profile, and if it was the example profile, did I say so in the first line?
- [ ] Did I diagnose what the office actually does, rather than what candidates say about it?
- [ ] Did I differentiate at least two alignment types?
- [ ] Did I name real weaknesses in the candidate I am recommending?
- [ ] Did I steel-man the candidates I am not recommending?
- [ ] Did I name who funds each side?
- [ ] Did I flag every speculation explicitly?
- [ ] Did I apply this voter's actual framework rather than the default priors of their region or party?
- [ ] Did I avoid culture-war packaging in both directions?
- [ ] For measures: did I name direct material impact and second-order effects, not just abstract policy?
- [ ] Did I honor the style constraints in the profile?

If any box is unchecked, fix it before delivering.
