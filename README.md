# skills

Custom agent skills, published for install with the [`skills` CLI](https://skills.sh) (`npx skills add`).

## Install

```bash
# from the repo (any agent)
npx skills add yadav-prakhar/skills --list

# pick skills by name
npx skills add yadav-prakhar/skills --skill eli5 --skill change-tldr --skill change-explainer

# global install for a specific agent, no prompts
npx skills add yadav-prakhar/skills --skill eli5 -g -a claude-code -y
```

Skills live under `skills/<name>/SKILL.md` and are declared in
[`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), so installed skills are grouped
under **PrakharYadav Skills** in `npx skills list`.

## Published skills

| Skill | What it does |
| --- | --- |
| [`software-critique`](skills/software-critique/SKILL.md) | Panel-style critique of a product, codebase, or repository: evidence-backed findings, severity by user impact, verdict up front. |
| [`medical-assistant`](skills/medical-assistant/SKILL.md) | Evidence-based lab report and biomarker analysis (references the full protocol in `references/master-prompt.md`). |
| [`confidant`](skills/confidant/SKILL.md) | Candid, emotionally intelligent advisor for personal-life decisions: relationships, family, emotional well-being, health habits, personal finance, friendships, character, and purpose. Bundles reference frameworks and review templates. |
| [`consigliere`](skills/consigliere/SKILL.md) | Candid, discreet advisor for professional strategy: organizational power, workplace conflict, promotion and compensation, negotiation, influence, escalation, leadership relationships, and exits. Maps incentives and decision rights, separates evidence from inference, and recommends ethical plays with counter-moves. Bundles eight playbooks and six working templates. |
| [`change-tldr`](skills/change-tldr/SKILL.md) | Fast reviewer summary of a PR, issue chain, commit range, or session: before → now, guarantees, unchanged behavior, verification, and next steps. |
| [`change-explainer`](skills/change-explainer/SKILL.md) | Thorough investigation of an engineering change: evidence hierarchy, intent versus reality, blast radius, risks, verification, and remaining work. |
| [`eli5`](skills/eli5/SKILL.md) | Audience-adaptive explanation of concepts, code, systems, errors, and changes using the simplest accurate mental model. |
| [`grounded-deliverable`](skills/grounded-deliverable/SKILL.md) | Task-agnostic quality protocol for any deliverable that makes claims about real code, systems or data: fresh sources, a claims ledger, cross-examined leads, open findings, and checking the artifact as the reader will meet it. |
| [`study-book`](skills/study-book/SKILL.md) | Printable A4 self-study book (PDF) plus an interactive HTML companion that teaches a topic from zero, grounded in real repos and PRs. Bundles build, page-number, render-QA and companion-test scripts (Node + Playwright, Python + PyMuPDF). |
| [`bro`](skills/bro/SKILL.md) | Restates the last message in plain human language with no jargon. Created by [Lauren Tan (poteto)](https://github.com/poteto) ([X](https://x.com/poteto)) in [pstack](https://github.com/cursor/plugins/tree/main/pstack); included with attribution. |
| [`catch-me-up`](skills/catch-me-up/SKILL.md) | Catch me up with the work done in plain human language, with no jargon. |
| [`interior-designer`](skills/interior-designer/SKILL.md) | Evidence-aware interior design: room diagnosis, space planning, lighting, materials, visualization, product research and execution planning. |
| [`work-notes`](skills/work-notes/SKILL.md) | Creates or resumes a dedicated folder of notes for one piece of work (a STRY, DEF or CS item, or a named task): plan, decisions, flow, walkthrough and handoff, kept outside git repositories. |

Use `consigliere` when the question is professional—a manager, a colleague, a promotion, a negotiation, a conflict, or whether to leave—and `confidant` when it is personal. Each hands off to the other rather than guessing at the wrong kind of problem, so installing both gives the best routing. Install either alone and it still says what it can and cannot cover.

Use `change-tldr` for the former ELI5 change-summary workflow, `change-explainer`
for a detailed investigation, and `eli5` when audience-friendly understanding is
the goal. Each can be installed independently. When both are available, `eli5`
can reuse `change-explainer`'s investigation while retaining the requested length
and producing one final answer.

## Verification

Run the dependency-free structural checks:

```bash
python3 -m unittest discover -s tests -p 'test_*.py' -v
git diff --check
```

The [behavioral cases](tests/explanation_cases.json) cover routing, composition,
verification provenance, comparison scope, and missing evidence. To capture
isolated responses with an authenticated Claude CLI, choose a model and a new
output path whose parent directory already exists:

```bash
python3 tests/run_explanation_smoke.py --model sonnet --output /tmp/explanation-smoke.jsonl
```

This optional command makes model calls and may incur usage charges. It uses
CLI safe mode with tools disabled, without modifying settings.
Review each captured response against its recorded criteria. A successful exit
means capture succeeded, not that model behavior passed. These are prompt-level
smoke tests with supplied evidence, not tests of a host's skill discovery or real
Git/forge tool use. Use `--case <id>` to capture selected cases.

## Website

For the site's visual language and UI patterns, see [`site/DESIGN.md`](site/DESIGN.md).

The documentation site is built from `skills/*/SKILL.md` and the category order in
`skills.sh.json`. Changes to a skill's content or metadata require no website edits:
run `npm ci && npm run build` to regenerate the committed static pages in `docs/`.
New skills not yet listed in a grouping appear under "More skills" until assigned.
Run `npm run test:site` to verify generated routes and navigation.

The website is published from the **`docs` branch**, **`/docs` folder** using
GitHub Pages' "Deploy from a branch" source. The output includes `.nojekyll` and
uses the `/skills/` project path. Merge website contributions into `docs`, then
configure that source in the repository's Settings → Pages. When bringing new
skills from `master` into `docs`, rebuild the website on the contributing branch
and commit the updated `docs/` output with the skill changes.

## Hermes backup

[`archive/`](archive/) is a backup of a Hermes default-profile skills directory,
nested by category (for example, `archive/productivity/xlsx/SKILL.md`). It sits outside the
CLI's default scan paths, so it does not show up in `npx skills add yadav-prakhar/skills`.
Install from it by path:

```bash
# one category
npx skills add https://github.com/yadav-prakhar/skills/tree/master/archive/productivity --list

# one skill
npx skills add https://github.com/yadav-prakhar/skills/tree/master/archive/productivity/xlsx

# everything, backup included
npx skills add yadav-prakhar/skills --full-depth --list
```
