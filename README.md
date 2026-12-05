<div align="center">

<br>

<img src="assets/oh-my-hermes-wordmark.png" alt="OH-MY-HERMES" width="70%">

<br>
<br>

<img src="assets/omh-logo.png" alt="oh-my-hermes logo: the oh-my-hermes character in bold black line art on a white rounded-square tile" width="200">

<br>
<br>

**The ultrawork agent with AI coworkers wired into you. Just type `dag-ulw`.**

**oh-my-hermes** is an operating layer for [Hermes Agent](https://github.com/NousResearch/hermes-agent).<br>
You keep talking to Hermes. OMH puts a coworker with its own skill and model on each lane, in parallel.<br>
It never patches or replaces Hermes, and it never reports planned work as done.

</div>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [oh-my-hermes-Windows-x64.exe](../../releases) | Run installer → launch omher |
| **Linux x64** | [oh-my-hermes-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [oh-my-hermes-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [oh-my-hermes-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

<br>

## What you get

- **The right model for every lane.**<br>
  Each lane is tagged with a work category: `ultrabrain`, `deep`, `visual-engineering`, `quick` and more.<br>
  The category picks that lane's model chain and reasoning effort, and you can edit every chain.<br>
  When a provider rejects a model, the chain moves to the next one instead of silently downgrading.<br>
  `omh model` opens the picker.

- **`/dag-ulw` graph runs.**<br>
  Your goal becomes a graph of small nodes, and the ready ones run in parallel.<br>
  Each node runs on its category's model and effort; nodes running at once never share a write scope.<br>
  A separate node checks the goal, and failed nodes are repaired before the report.

- **Expert skills on demand.**<br>
  A hundred-plus `omh-*` specialists: frontend, backend, Rust, security review, verification gates.<br>
  You never call them; the router loads the right ones into the run as tool calls.

- **LSP in the loop.**<br>
  Definitions, references and renames come from the language server, not text search.<br>
  Aliases, re-exports and shadowed names are renamed by meaning, not by matching text.<br>
  Off by default; enable `lsp_tools` in the OMH plugin settings.

- **Long-term memory you can trust.**<br>
  Nothing is remembered silently: each candidate is kept, refused or deferred with a written reason.<br>
  The next session gets a recall pack ranked for its task and cut to a token budget.<br>
  Hermes' own memory is never read or patched.

- **OMH Native.**<br>
  Bare `omh` opens OMH's own TUI on Hermes' gateway; switch its launch look with `/theme`.<br>
  `/dag-ulw` prints the box graph, then a live lane tree with each lane's model, effort and tokens.<br>
  Steer or interrupt an agent from the agent list, run a `!` shell line, and rewind with Esc Esc.

- **Evidence before "done".**<br>
  Every status names its stage and how sure OMH is about it.<br>
  `Plan · not run` · `Code · reported done` · `Test · verified`<br>
  A run counts as verified only when a test, review or CI gate actually passed.

<br>

<div align="center">

### omher desktop

<img src="assets/omher-hero.webp" alt="The omher desktop app in dark mode: the sidebar has Tasks with GitHub, GitLab and Linear, then the bot Kami with three threads it opened, each its own chat in a different live state (Fix flaky login test is running with Claude Code at work, Write 2.4 changelog needs you to allow gh pr create, Bump mobile SDK is done with PR #418 open), and TERMINALS in three named folders, each with its path and git branch: api-server (release/2.4) holds a side-by-side split of Codex reviewing 2.4 and Claude Code migrating the database, oh-my-hermes holds an OMH session running a /dag-ulw release plan, and tern-web holds a Claude Code session that rang with news, each with its CLI's logo; Kami's chat holds the morning check-in, the ask that opened the three threads and a live answer about a slow nightly build" width="900">

Your Hermes bots and coding agents, in one window.

</div>

<br>

## Graph Engineering

**Just type `/dag-ulw`, and you're a graph engineering master.**

Your goal becomes a graph of small nodes that run in parallel, each on its own model.<br>
A separate node verifies the goal before you get the report.

<p align="center">
  <img src="assets/omh-dag-ulw-tui.gif" alt="The OMH TUI running /dag-ulw: the prompt is typed, the box graph of seven lanes is defined, the lanes run layer by layer on Claude Opus 5.5, GPT-6.1 Sol, DeepSeek V4.1 Flash, GLM 5.3 and Kimi K3.1 Pro, and every lane ends accepted" width="900">
</p>

## Others

<details>
<summary><b>Verify or troubleshoot</b></summary>

```sh
omh doctor
```

```sh
# Set the model per work category (arrow keys: category, ←→ head model, -/+ effort);
# the same picker opens inside the OMH TUI (bare omh) as /omh-model:
omh model
# To onboard a new model family, use this skill in Hermes:
/omh-model-setup
```

</details>

<details>
<summary><b>Reference</b></summary>

### Ultra-Skills

<!-- omh:ulw-inventory:begin (generated: uv run python -m omh.cli docs ulw-inventory; source: src/skills/catalog.py) -->
Ten `ulw-` workflows. Say the trigger in chat — Hermes routes the
rest.

| Workflow&nbsp;command | What it does |
| --- | --- |
| ⚡ `ulw-context` | Aligns reviewed project terms, captures confirmed candidates, and interviews the next decision frontier without giving terminology routing authority. |
| ⚡ `ulw-interview` | Asks one question at a time until it knows exactly what you want. |
| ⚡ `ulw-research` | Digs through real code and the live web, keeps sources, and verifies anything doubtful. |
| ⚡ `ulw-plan` | Builds a reviewed plan: options compared, risks named, done-criteria agreed. |
| ⚡ `ulw-work` | Runs an accepted plan in parallel lanes that never touch the same file. |
| ⚡ `dag-ulw` | Runs a big job as a graph of small parallel nodes, verifies the goal with a separate node, and repairs what failed. |
| ⚡ `ulw-maestro` | Runs a delegated task on Claude Code or Codex — prompt composed from the CLI's own installed skills, spawned live with a dock row and a steerable session. |
| ⚡ `ulw-loop` | Cycles plan → build → review until the goal actually passes. |
| ⚡ `ulw-qa` | Attacks the build with hostile scenarios and fixes what breaks. |
| ⚡ `ulw-perf` | Measures where it is actually slow or expensive, then fixes one hot path at a time. |
<!-- omh:ulw-inventory:end -->

#### Recommended set

Type these at the Hermes prompt. The `ulw-` prefix picks the workflow; the
rest is your request in plain words.

**1. Shape it.** `ulw-interview` when the idea is still fuzzy, `ulw-plan` when
the change is known but risky.

```text
❯ ulw-interview: I want a CLI that tracks the ISS and warns me before it passes overhead
❯ ulw-plan: analyze this project's circular dependencies and plan the refactor
```

**2. Build it.** `ulw-work` runs the accepted plan in parallel lanes that never
edit the same file.

```text
❯ ulw-work: run the accepted plan
```

**3. Finish it.** `ulw-loop` keeps cycling until the gate you name passes.

```text
❯ ulw-loop: keep going until npm test passes
```


### How it works with Hermes

Hermes Agent already runs the loop. OMH decides what goes into it: which
model and effort each lane gets, who owns the code change, which skills
apply, and what counts as done. Two rules hold everywhere: model choice
and coding ownership are separate decisions, and nothing prepared is ever
reported as executed. The generated catalog, triggers, and evidence rules
live in Workflow Reference.

### The workflow

**Understand → Research → Decide → Plan → Execute → Verify → Operate → Learn**

| Stage | What happens |
| --- | --- |
| Understand | Confirm the intent, constraints, project terms, and stop conditions. |
| Research | Replace assumptions with source-backed product, code, or operational context. |
| Decide | Make the options, tradeoffs, and decision owner explicit. |
| Plan | Turn accepted scope, coding ownership, tests, and done criteria into an executable plan. |
| Execute | Dispatch bounded work to the selected owner and track what actually runs; a prepared handoff is not execution evidence. |
| Verify | Base the verdict on observed test results, review findings, CI status, and runtime evidence. |
| Operate | Keep release health, incidents, rollback state, and follow-up work visible. |
| Learn | Promote reviewed, scoped lessons into project memory or workflow improvements. |

**Highlights**

| Intelligence | What OMH adds |
| --- | --- |
| 🧭 **Mixture-of-models routing** | Every delegated lane lands on a category (model + reasoning effort) at dispatch time. Chains fall through when a provider rejects a model, and a child that did no work shows `failed`, never a green row. |
| 🎛️ **Per-family calibration** | Prompting is tuned per model family and generation — GPT-6 Astra, GPT-5.6, Claude 5.5, GLM 5.3, Kimi, Gemini, Qwen, DeepSeek and more — and each tune is kept only while the benchmark pair says it helps. |
| 🗂️ **Categories you own** | Shipped model categories, with `omh model-chains set` to reorder, an entitlement interview that reorders chains per machine, and a live view of what a request would route to before it runs. |
| 🖥️ **Native TUI surface** | The OMH HUD (live rows with category, turns, cost, cache), the phase todo above the prompt, `parallel shot ×N`, full-row diff bands, and a theme of your own — in the OMH TUI bare `omh` opens, never patching Hermes. |
| ⚡ **Observed parallel work** | Independent work splits into fanout units with disjoint file ownership, admission control under provider pressure, typed result sidecars, and verification gates that read what came back. |
| 💸 **Priced cost telemetry** | Token counts and dollar figures on every HUD row and run summary, priced from a rate table that cites its source; an unpriceable run reads `unknown`, never `$0`. |
| 🧠 **Long-term project memory** | A file-backed memory provider Hermes loads, admission and retention policies, reviewer-gated writes, and recall packs with freshness and budget — Hermes' own memory stays untouched. |
| 🔎 **Structural code search** | A measured `ast-grep` playbook (28 languages, grep fallback) and `omh codegraph uml` for a repo-wide architecture picture, injected where executors read code; `omh codegraph tests --changed` names the tests a change reaches. |
| 🛡️ **Guardrails you write** | Toolcall rules that block an off-script call with your own rule text, a completion-integrity gate that refuses stubs and skipped tests as evidence, and an approval tier for risky actions. |
| ♾️ **Ultra workflow engines** | Parallel delivery lanes, measured goal loops with ledgers and real completion gates, and decision-frontier interviews before any engine runs — listed in Ultra-Skills above. |
| 📦 **A deterministic catalog** | A hundred-plus installable skills generated from one source, routing precision corpora with negative controls, and drift gates that fail CI on a single divergent byte. |

### Evidence before claims

OMH never reports that work happened unless it watched it happen. Every status
you see has two parts: the stage, and how sure OMH is about it.

| You see | It means |
| --- | --- |
| `Plan · not run` | A prompt or plan is ready. **Nothing has run yet.** |
| `Code · running` | An executor is running now, and OMH is watching it. |
| `Code · reported done` | The executor said it finished. Nobody checked the result. |
| `Test · verified` | A test, review, or CI gate actually passed. |

An executor saying it is done is not the same as anything having been
checked, and most tools spell both "complete". Capability impact is reported
across separate dimensions rather than one marketing score. The product A/B lane that
compares Hermes alone with Hermes through OMH has its corpus and offline pilot
in place, and no measured run is published yet.

</details>

## License

MIT. The Kami mascot and the oh-my-hermes and omher logos are brand assets of the project and are not covered by the MIT licence.<br>
Built in the open with our contributors as part of Team Art & Engineering.
