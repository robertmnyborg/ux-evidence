# ux-evidence

A Claude Code skill that makes an agent ground UI and UX work in evidence before it writes UI code: who the user is, which one pain the screen solves, what must be true, and which number will tell you it worked or should be killed.

## Install

Claude Code:

```
/plugin marketplace add robertmnyborg/claude-harness
/plugin install ux-evidence@claude-harness
```

Codex, Cursor, and other agents that read `SKILL.md`, via the [skills CLI](https://skills.sh):

```bash
npx skills add robertmnyborg/ux-evidence
```

### Manual install

```bash
git clone https://github.com/robertmnyborg/ux-evidence
cp -R ux-evidence/skills/* ~/.claude/skills/
```

Requirements: Claude Code. No scripts or hooks.

## Failure it prevents

An agent asked for a new screen goes straight to polished mocks. Nobody named the user, the pain, or the launch bar, so the design gets judged on looks, ships on a flat A/B test, and quietly erodes trust over the following months.

## How

- **Six gates, scaled to the stakes.** Customer + evidence, one ranked pain, a press-release paragraph with hard FAQs, an assumption map, a cognitive walkthrough, and a launch bar (success metric, perception guardrail, kill condition, rollback). A copy tweak gets no gates; a new flow gets all six. Thresholds must be numbers, labeled provisional when no baseline exists.
- **Method picker.** Ten research method cards (expectation test, hotspot perception survey, density ladder, holdout survey, and others), each with setup, starting sample size, what to measure, when not to use it, and a solo version for one builder plus an agent.
- **Design principles.** 23 checks on density, trust, provenance, navigation, and attention vs importance. Numeric thresholds are labeled starting assumptions to replace with your own data.
- **Measurement.** A perception and trust question bank, a quarterly tracker blueprint, experiment guardrails, and criteria a metric must meet before it goes on a dashboard.
- **Demo check.** After the build, the agent walks the screens as a first-time user and points at a screenshot for each of five answers: who it is for, what you decided, whether the core loop holds, why they return in week three, and why they would want to use it.
- **Templates.** Research plan, design review, findings report, and demo check.

## It's working if

Before any UI code for a new flow, the agent has written who the user is, the one pain the screen solves, and a launch bar with a numeric success metric and a kill condition. A copy tweak goes straight through with no gates.

## Hand-offs

Optional companion skills, used if installed: `impeccable` (visual craft and critique), `trustworthy-insights`, `causal-claim`, and `job-card` (the last three from the author's analyst-rigor-skills repo).

## Credits

Builds on publicly documented methods: the Working Backwards press release and FAQ, the cognitive walkthrough (Wharton, Rieman, Lewis, Polson), story mapping (Jeff Patton), assumption mapping (David Bland), the value / usability / feasibility / viability risks (Marty Cagan), Nielsen Norman Group usability guidance, and Jaclyn Konzelmann's "What I Look For in an AI PM, Part 4" (the demo check). The gates and checks are my own synthesis.

## License

MIT. See `LICENSE`.
