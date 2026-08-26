# election-analysis

A Claude Agent Skill that turns a voter pamphlet, a sample ballot, a single race, or a ballot measure into structured, evidence-weighted analysis.

It is built around one idea: the method and the politics are separable. How you evaluate an office, read a measure's second-order effects, or check who funds a campaign committee is the same work regardless of your priors. What you conclude is not. So the analytical machinery ships in one file and your actual politics live in another, which means someone with the opposite politics can fork this and it still works.

## Contents

```
SKILL.md                            # trigger metadata, workflow, output structures
references/
  decision-framework.md             # the analytical method, jurisdiction and value neutral
  profile.example.md                # a fictional voter profile, used as fallback
  profile.template.md               # blank template plus the interview questions
```

`SKILL.md` stays small so it can sit in context whenever the skill triggers. The reference files load only when an analysis is actually being produced. That is progressive disclosure, and it is why the skill does not burn context on every unrelated conversation.

## Setup

```bash
git clone https://github.com/tituscapilnean/election-analysis.git ~/.claude/skills/election-analysis
```

For a single project, clone into `.claude/skills/election-analysis` instead. Restart Claude Code and confirm with `/skills`.

Then build your profile. Either copy the template and fill it yourself:

```bash
cd ~/.claude/skills/election-analysis/references
cp profile.template.md profile.md
```

Or ask Claude to interview you: "build my voter profile for the election-analysis skill." It will ask eight questions and write the file.

Until `profile.md` exists, the skill runs on the fictional example profile and says so in the first line of every output. That is deliberate. An analysis calibrated to a stranger's priors that looks calibrated to yours is worse than no analysis at all.

`profile.md` is gitignored so a fork does not accidentally publish your politics.

## Claude.ai and Claude Desktop

Settings, then Capabilities, then Skills, then upload a packaged `.skill` file. To build one from source:

```bash
cd .. && zip -r election-analysis.skill election-analysis -x '*.git*'
```

The archive needs a single top-level folder containing `SKILL.md`, which is why the zip runs from the parent directory. Note that the uploaded version is a snapshot, so re-upload after editing your profile.

## What it does

- Inventories a full ballot and ranks contests by stakes before going deep, since attention and leverage are usually mismatched and the bottom of the ballot is where a single vote counts most.
- Evaluates each office by its actual authority rather than by campaign rhetoric, using per-office frames for executive, legislative, technical, legal, educational, judicial, and special-district seats.
- Names the funders on each side of every measure. Committee filings are the highest-signal and least-read data on any ballot.
- Distinguishes substantive, pragmatic, contrarian, and protest alignment explicitly, so "best candidate" and "best use of your vote" stay separate questions.
- Steel-mans the candidate it does not pick and names weaknesses in the one it does.
- Projects second-order effects on measures, because price caps, targeted taxes, and term limits all behave differently in year three than in year one.
- Flags every prediction as speculation and attaches a confidence level to every recommendation.

## What it will not do

It will not tell you a candidate is good because their party is yours. It will not repeat campaign copy. It will not fabricate a voting record it cannot verify, and it will not fill a gap in your profile with the default politics of your zip code.

## License

MIT.
