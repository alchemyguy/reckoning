# Reckoning

**Make AI attack your spec instead of flattering it.**

Most AI makes your spec longer. Reckoning makes it survive contact with reality. It runs an **isolated** strongest-case and harshest-case review of your spec — the praise engine and the critic never see each other, so you get a real bull case and a real bear case, not one hedged "balanced" take. And before it shows you anything, **it makes you commit your own assessment first** — then diffs your judgment against the AI's. It ends with a verdict: **proceed / descope / kill**.

Runs inside your own agent session. No API key, no separate account.

## Install

The quickest way is the portable `reckon` skill. It has no dependencies to install and only needs Node 18+. For Claude Code:

```bash
git clone https://github.com/alchemyguy/reckoning.git
mkdir -p ~/.claude/skills
cp -R reckoning/portable/skills/reckon ~/.claude/skills/
```

Using Cursor, Copilot, Codex or another agent? Copy the same folder into that agent's skills directory. See [Portable skills](#portable-skills-cursor-copilot-codex-and-other-agents) for the smaller single-purpose skills.

## Use

Start a new session in the project that holds your spec, then run:

```
/reckon path/to/your-spec.md
```

You'll be asked for your own take first. Then Reckoning dispatches two isolated subagents, validates their output against strict schemas, and renders a severity-ranked verdict.

### Two modes

`/reckon` first asks whether your input is a **raw idea** or an **existing spec**:

- **Raw idea** → Reckoning runs a short clarifying interview, drafts a PRD from your answers (flagging every assumption — no web research yet), then red-teams it. You see the draft alongside the verdict, after you've given your own take.
- **Existing spec** → it red-teams the spec you provide directly.

Both paths end in the same isolated praise-vs-critic review, the cognitive-forcing pause, and a proceed/descope/kill verdict. See [`examples/forge-pulse/expected-prd.md`](examples/forge-pulse/expected-prd.md) for a Mode A draft PRD (drafted from the interview only — note the empty citations and flagged assumptions) and [`examples/forge-pulse/expected-verdict.md`](examples/forge-pulse/expected-verdict.md) for the verdict.

## Portable skills (Cursor, Copilot, Codex and other agents)

The same flow ships as four self-contained skills in the open `SKILL.md` format, in [`portable/skills/`](portable/skills):

| Skill | What it does |
|---|---|
| [`reckon`](portable/skills/reckon) | Full flow: raw idea or spec → isolated praise vs. critic → proceed/descope/kill verdict |
| [`spec-red-team`](portable/skills/spec-red-team) | Red-team an existing spec/PRD (Mode B only) |
| [`idea-to-prd`](portable/skills/idea-to-prd) | Interview → honest draft PRD with flagged assumptions (Mode A only) |
| [`spec-premortem`](portable/skills/spec-premortem) | Critic only: severity-ranked failure modes + market-skeptic check |

Each folder is self-contained: copy it into your agent's skills directory. The validator and renderer are bundled into one short, readable, dependency-free `scripts/reckoning.mjs` (Node 18+, no `npm install`). On agents without subagents, the review runs as separate sequential passes and says so in the output.

These folders are generated. Edit `portable/src/<skill>/SKILL.md`, `agents/*.md` or `src/`, then run `npm run build:skills`. A test fails if the committed output is stale. `npm run pack:skills` also writes upload-ready zips to `portable/dist/`. Marketplace listing copy is in [`portable/LISTINGS.md`](portable/LISTINGS.md).

## Run it as a Claude Code plugin

The repo is also a Claude Code plugin with dedicated praise, critic and synthesizer agents. It needs Node 24+ and its npm dependencies:

```bash
cd reckoning && npm install
claude --plugin-dir /path/to/reckoning
```

Then run `/reckoning:reckon path/to/your-spec.md`.

## Why it's different

- **Isolated adversarial review** — praise and critic run in separate contexts; neither anchors the other.
- **Cognitive forcing** — you commit your judgment before the AI reveals its own. The fix for anchoring on the machine.
- **Structured & severity-ranked** — typed findings, consistent run-to-run, with a real proceed/descope/kill verdict.

## Example

See [`examples/forge-pulse/expected-verdict.md`](examples/forge-pulse/expected-verdict.md) for a real verdict generated from a sample PRD.

## License

MIT
