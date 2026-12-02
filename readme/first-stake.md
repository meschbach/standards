# README.md: A First Stake

Status: provisional working note. This is a first stake, not a final standard. It is deliberately
opinionated where the evidence is strong and explicitly provisional where it is not. The goal is to
stop re-litigating the same README arguments by separating three things: what readers need, what the
research actually shows, and what we will do by default.

## 0. The short version

- A README is a **router with a small cache**, not a manual. It caches the few facts needed to decide
  and start; it routes everything else to the right artifact.
- Design the **first screen** for triage and the **second screen** for first success. Everything after
  that is routing.
- Use **one category set, three weightings**: applications, CLIs, and libraries need the same
  information, but in different proportions and forms.
- **Examples are the contract.** A runnable snippet is worth more than a paragraph of adjectives, and
  it should be tested like code.
- **Maintenance is part of the design.** Installation instructions and API examples rot; the README
  needs an owner, a trigger for updates, and CI checks.

## 1. The framing

A README is the front page of a repository. It is not the manual, the API reference, the changelog,
the contribution guide, or the design document. Its job is to help a reader do three things:

1. **Decide whether this software is for them.** What is it, who is it for, is it alive, what does it
   cost, and what is it not?
2. **Reach a first successful use.** Install it, run it, import it, or open the demo, and see the
   expected result.
3. **Find the artifact that answers their next question.** Docs, reference, guides, support,
   contribution, license.

GitHub's own phrasing is close to this: what the project does, why it is useful, how to get started,
where to get help, and who maintains it. Peter Hilton reduces it to three reader questions: *Should I
use this? How can I use it successfully? How can I participate?* The empirical coding scheme from
Prana et al. produces the same shape from the bottom up (What, Why, How, When, Who, References,
Contribution).

A useful definition of done:

> A stranger can tell in about 30 seconds whether the project applies to them, reach a first
> successful result in about 5 minutes without reading source, and find the canonical docs or support
> channel in one click.

This is why "short README" versus "long README" is the wrong argument. A README can be long if every
part still does one of those three jobs. It is too long when it starts doing another artifact's job,
and too short when it leaves the reader unable to decide or start. Kira Oakley's version is still the
best one-line rule: *as short as it can be without being any shorter.*

### 1.1 Diátaxis, applied

Diátaxis separates documentation by the need it serves: tutorials (learning), how-to guides (goals),
reference (information), and explanation (understanding). A README is mostly **orientation and
explanation**, plus the smallest possible **tutorial**. It is not reference, and it is not the full
how-to collection.

That framing resolves most README churn:

| README content | Diátaxis form | What belongs there |
|---|---|---|
| One-liner, purpose, status | explanation / orientation | the decision |
| Quick start | tutorial | the first success |
| "Common tasks" list | how-to index | routes to guides |
| "API at a glance" | reference index | routes to reference |
| Architecture, trade-offs | explanation | links out, not a treatise |

If a paragraph does not help the reader decide, start, or route, it probably belongs in `docs/`, the
wiki, a design note, or the changelog.

## 2. What the evidence says

### 2.1 What READMEs actually contain

Prana et al. manually annotated 4,226 sections from 393 randomly sampled GitHub READMEs and derived
eight content categories. The distribution is the most useful single fact in the README literature:

| Category | Share of sections | Share of files | Reader question |
|---|---:|---:|---|
| What | 16.7% | 97.0% | What is this? |
| How | 58.4% | 88.5% | How do I use it? |
| References | 20.3% | 60.8% | Where do I learn more? |
| Who | 7.6% | 52.9% | Who maintains it / who is the community? |
| Contribution | 2.9% | 27.8% | How do I participate? |
| Why | 2.7% | 25.7% | Why does this exist / why this instead of that? |
| When | 4.3% | 21.4% | What is its status, version, roadmap? |
| Other | 1.4% | 6.9% | — |

(Sections are multi-label, so section shares sum above 100%.)

The finding is not "READMEs are bad." It is more specific: **What and How are nearly universal; Why
and When are rare.** Most READMEs already tell you how to install and run something. The
differentiator is purpose, status, and an explicit boundary. That is also where a reader's decision
actually happens.

The npm study by Ikeda et al. (43,900 JavaScript packages) adds a type dimension: Usage, Install, and
License are common across packages, but application-specific packages more often include "options,"
while library packages more often include "install" and "license." Even in a single ecosystem,
README emphasis tracks what the software is.

### 2.2 Structure, popularity, and contributor signals

Several studies find a relationship between README structure and project outcomes. The strongest
readings:

- **Liu, Noei & Lyons (2022)** studied 14,901 Java repositories. On average, 83.47% of English
  READMEs did not include the sections GitHub recommends. Repositories whose READMEs were more
  aligned with the guidelines tended to receive more stars. Project name, usage, installation,
  license, code snippets, and images were associated with more stars. They identified 32 structural
  clusters; the most frequent structures belonged to *less* popular repositories — the average README
  is not the target.
- **Wang, Wang & Chen (2023)** studied README updates and popularity across 5,000 repositories in
  more than 20 languages. README update interval was an important factor; popular repositories
  updated references (about 47% of sampled updates), while non-popular repositories mostly updated
  "how to use" content (about 34%). A stale README is a measurable liability, and the kind of
  staleness differs by project maturity.
- **Qiu et al. (2019)** interviewed 15 contributors and analyzed 9,977 projects. The README was a
  signal every participant mentioned — "a project's welcome mat." In the quantitative model,
  projects with more comprehensive READMEs (more headers) were significantly more likely to attract
  new contributors. The interviews added what readers look for: what it does, how to get started,
  what a newcomer could work on, and what guidelines to follow.
- **Prana et al. (2019)** also found that only about a quarter of READMEs include the "Why." Including
  purpose is a cheap way to differentiate a project from a crowd of similar repositories.

**Caveat:** these are correlational studies, and stars are a proxy for popularity, not a direct
measure of README quality. Popular projects may write better READMEs *because* they are popular, not
only the other way around. The plausible mechanism is reduced uncertainty for users and contributors,
but "add badges and you will get stars" is not supported.

### 2.3 Maintenance is the hidden cost

READMEs are not write-once artifacts:

- **Kamei et al. (2021)** found that initial READMEs tend to contain what the project is and how to
  use it; later versions add status, team, and contribution information. On average, **3.6% of
  commits included a README modification**, and READMEs with more content were updated more
  frequently. The document grows into a maintenance obligation.
- **Gao, Treude & Zahedi (2025)** studied 400 repositories and 1,163 README commits focused on
  installation instructions. They found six categories of change (pre-installation, installation,
  post-installation, help information, presentation, external resources) and three triggers: errors
  in previous documentation, codebase changes, and a desire to improve the docs. Installation
  instructions are a churn hotspot because dependencies, platforms, and package managers move.
- **Wang et al. (2023)** found that update behavior differs between popular and non-popular
  repositories, but both need periodic attention; references and usage drift.

The design implication is not "write more docs." It is **design for change**: keep the quick start
small and executable, link to canonical sources instead of copying them, and make stale instructions
fail loudly.

### 2.4 What "quality" means to readers

The documentation-quality literature is consistent about what hurts:

- **Uddin & Robillard (2015)** surveyed 323 professional developers and analyzed 179 API documentation
  units. The three severest problems were **ambiguity, incompleteness, and incorrectness**. Content
  problems mattered more than presentation problems, and six of the ten problems were described as
  "blockers" that made developers abandon an API. This is the empirical basis for "examples must be
  correct" and "say what you do not cover."
- **Aghajani et al. (2020)** surveyed 146 practitioners. The quality attributes they cared about were
  correctness, completeness, up-to-dateness, readability, and usability. Superfluous content and
  duplicated content were major maintainability complaints. Different documentation types are useful
  for different tasks, which is another argument for routing rather than stuffing.
- **Sohan et al. (2017)** ran a controlled study with 26 experienced engineers and found that without
  usage examples, developers made errors with data types, formats, required headers, and request
  bodies. Their documentation guidance reduced errors and improved success and satisfaction.
  Examples are not decoration; they are part of the interface.
- **Write the Docs** puts the priority sharply: incorrect documentation is worse than missing
  documentation. Prefer a small accurate surface to a large speculative one. Documentation should be
  skimmable, exemplary, consistent, and current, and should accept some repetition (ARID) without
  duplicating the same fact in two places.
- **van Loggem (2014)** complicates the "nobody reads the documentation" folklore: people do consult
  documentation, but they also consult other sources, and they choose based on the situation. The
  practical lesson is findability: the README must be searchable, linkable, and clear about where the
  canonical answer lives.

### 2.5 What the evidence does not say

Be honest about the limits:

- There is **no single mandatory template**. GitHub's recommended sections, Standard Readme's
  ordering, and the exemplars below are all different. The categories recur; the headings do not.
- **Longer is not better.** A README can be too short to be useful, but it can also be a speculative
  manual that rots. The evidence supports "complete for the decision and first use," not "complete
  for the whole product."
- **Badges, screenshots, and logos are signals, not substance.** They can help a reader triage, but
  they do not substitute for a working install path or an accurate example.
- **A README cannot rescue a bad product.** It can only reduce the cost of discovering a good one.
- **Causality is not established.** Treat the popularity studies as design hints, not guarantees.

## 3. The three reader contracts

The same categories serve all three software types, but the *center of gravity* changes. This table
is the core of the stake:

| Dimension | Application | CLI | Library |
|---|---|---|---|
| Primary reader | end user, operator, evaluator | operator, scripter, evaluator | developer integrating |
| First decision | "Does this solve my problem, and can I run it?" | "What does it do, and what do I type?" | "What problem does it solve, and what is the API?" |
| First success | a running instance or a demo | install + one command | install + import + one call |
| Proof | screenshot, demo, short recording | terminal output, asciinema, benchmark | minimal runnable code, expected output |
| README center | outcome, run/deploy, configuration | install, command map, reference link | install, example, API map, compatibility |
| Depth lives in | docs site, deployment/ops guide | `--help`, man page, docs site | API reference, guides |
| Common failure | brochure with no run path | wall of flags, stale install | prose essay, no example, stale API |

The rest of this section spells out the type-specific contract.

### 3.1 Applications

**Reader contract:** "Convince me it solves my problem, then let me run it or try it."

An application README is a product page and an operations starting point. The reader may be an end
user who will never read code, an operator deciding whether to self-host, or a developer evaluating
whether to adopt the service. The README must answer "what is it, what does it look like, is it
alive, and how do I get a running instance?" before it explains architecture.

**Default content, in rough order:**

1. Name and one-sentence description: what it is, for whom, and the outcome.
2. Status and maturity: stable / beta / experimental, hosted / self-hosted, supported platforms,
   license.
3. Visual proof: a current screenshot, short GIF, or demo link. Alt text is mandatory.
4. Quick start: the shortest path to a running instance (Docker Compose, one command, hosted signup),
   with prerequisites and expected result.
5. Core capabilities: a short, outcome-oriented list, not an exhaustive feature inventory.
6. Configuration essentials: the three to five settings a new operator will need; link to the full
   configuration reference.
7. Operations notes: backup, upgrade, security, telemetry, and any "do not do this in production"
   warnings. Put data-loss warnings near the top, not in a footnote.
8. Where to get help: docs, issues, chat, support policy.
9. Contributing: a link, not a copy of `CONTRIBUTING.md`.
10. License.

**Optional:** architecture diagram, roadmap, benchmarks, alternatives, translation links, migration
guide, hosted-vs-self-hosted comparison.

**Exemplars:** Immich (visual proof, demo credentials, backup warning, i18n links), Ollama
(platform-specific install, first command, API snippet).

**Anti-patterns:** a marketing page with no "run it" path; screenshots that do not show the product;
"coming soon" promises; configuration dumps; a feature list longer than the quick start.

**Maintenance note:** the quick start is code. Test it in CI or in a scheduled smoke test. Keep demo
credentials current, and update screenshots when the UI changes in a way a reader would notice.

### 3.2 Command-line tools

**Reader contract:** "Let me install it and run the right command without reading the source."

A CLI README is a tutorial plus a map. The reader is usually technical, in a hurry, and comparing
tools. They need the install path for their platform, one canonical command with real output, and a
clear route to the full reference. They do not need every flag in the README; they need to know that
the flags exist and where to find them.

**Default content, in rough order:**

1. Name and one-line description, including what it replaces or why it is different.
2. Install for each supported platform, package manager first, then binary or script. State OS/arch
   support.
3. One canonical first command with realistic output. If the tool is interactive, show the prompt.
4. A small task-oriented command map: three to seven common jobs, not an exhaustive flag table.
5. Global conventions: config file location and format, environment variables, exit codes, `--help`
   behavior, shell completions.
6. Link to the full reference: `--help`, man page, docs site, changelog.
7. Compatibility and migration notes, if the tool has breaking changes or a predecessor.
8. License.

**Optional:** benchmarks (with methodology), comparison table, asciinema recording, shell integration
recipes, plugin/extension docs.

**Exemplars:** ripgrep (plain description, quick links, screenshot, benchmarks with caveats, guide and
FAQ split), uv (benchmark image, highlights, install per OS, docs and `uv help` routing).

**Anti-patterns:** the README is the only reference; no output shown; install instructions that
assume one package manager; a flag table with no tasks; no platform support statement; "just run it"
with no prerequisites.

**Accessibility note:** CLIs are text interfaces, but that does not make them accessible by default.
The CHI 2021 study of CLI accessibility found that unstructured terminal output is the core problem
for screen-reader users. Provide an HTML version of the documentation, document output structure,
offer exportable output, and make error messages understandable when read aloud. Do not rely on
ASCII art or spinners as the only progress signal.

**Maintenance note:** version-pin examples, test install snippets, and link to `--help`/man instead of
copying their output. If the README contains a command map, review it when subcommands change.

### 3.3 Libraries

**Reader contract:** "Show me the smallest correct use, then get out of my way and point me to the
reference."

A library README is a quickstart and an API map. The reader is a developer who has already decided the
problem is relevant, or is close to deciding. They need to know that the library works in their
environment, see a correct example, and find the full reference. They do not need the README to
duplicate the generated API docs.

**Default content, in rough order:**

1. Name and one-sentence description: the problem it solves and the model it uses.
2. Install command for the ecosystem.
3. Minimal import + call example that runs, with expected output. One example, not a tour.
4. Compatibility: language/runtime versions, platforms, dependency policy, browser/Node support.
5. API at a glance: the three to six key entry points, types, or concepts, with links to reference.
6. Status: stable / experimental / maintenance-only / deprecated, and the support policy.
7. Link to full API reference, guides, and examples.
8. License.

**Optional:** badges, benchmarks, comparison with alternatives, migration notes, TypeScript/typing
notes, contribution link.

**Exemplars:** requests (one-line description, REPL transcript, install, supported Python versions,
feature list), Zod (docs link at the top, "What is Zod?", minimal code, install, basic usage).

**Anti-patterns:** "see the docs" with no example; an example that does not compile or omits imports;
no version support; the full API reference copied into the README; marketing copy with no install
command; an example that only shows the happy path when the library's value is in error handling.

**Maintenance note:** make the README example executable — doctest, a test fixture, or a snippet
extracted and run in CI. Generated API references should be linked, not pasted. Keep the compatibility
matrix current; that is often the first thing a library reader checks.

### 3.4 Hybrids

Most real projects are hybrids: an application with a CLI, a CLI that is also a library, a framework
that is both a library and a runtime. Do not let one README serve all three contracts at full depth.

**Rule:** declare the **primary reader** at the top, give that contract the first screen, and put the
secondary contracts below or behind a link. For example:

- Ollama: application first (install and run), CLI and API second.
- uv: CLI first (install, commands), library/API details in the docs.
- FastAPI: framework/library first (docs and source links, feature claims), deployment and ecosystem
  links later.

If the secondary audience is large enough to deserve its own first screen, that is a sign the project
needs a docs site with audience-specific landing pages, not a longer README.

## 4. Exemplar review

Six widely used READMEs, read as existence proofs of what works — not as templates to copy. Snapshot:
December 2026. The selection is biased toward popular projects; popularity is not proof of README
quality, and these projects may succeed despite parts of their READMEs.

| README | Type | Header (above the fold) | Get started | Learn more | What to copy | What not to copy |
|---|---|---|---|---|---|---|
| **Immich** | Application | Logo, one-liner, screenshot, i18n links, data-loss warning | Docs link, demo URL and credentials | Feature matrix, links to docs/roadmap/contributing | Visual proof, demo, safety warning, translations | A 30-row feature matrix that will need maintenance |
| **Ollama** | Application + CLI | Logo, one-liner | Install per OS, `ollama` first run | Integrations, REST API, model library | Per-platform install, first command, API snippet | Assuming the reader already knows which model to run |
| **uv** | CLI | Badges, one-liner, benchmark image | Install per OS/PyPI, `uv init` / `uv add` examples | Docs link, `uv help`, feature sections | Benchmark evidence, install matrix, docs/help routing | A long highlights list before the install |
| **ripgrep** | CLI | Plain title and description, badges, license | Install, quick links | GUIDE/FAQ, benchmarks, "Why should I use ripgrep?" | Quick links, honest benchmark caveats, guide/FAQ split | Huge benchmark tables that belong in a blog or guide |
| **requests** | Library | Title, badges, one-liner | REPL transcript, `pip install`, supported Python | Feature list, project/PSF links | Executable REPL example, explicit version support | A feature list that grows without bound |
| **Zod** | Library | Logo, one-liner, docs link, badges | Minimal schema example, install, basic usage | Features, docs | Docs-first header, smallest correct example | Duplicating the docs site in the README |

The pattern across all six: **the first screen answers what / for whom / is it alive; the second
screen gets you to a result; the rest routes.** The differences are in where the proof lives and how
much detail stays in the README. None of them put the full API reference in the README. None lead
with project history. All of them make the next step obvious.

## 5. The default skeleton

One skeleton, three weightings. The blocks are stable; the content inside them changes by type.

### 5.1 Three blocks

| Block | Reader job | Contents |
|---|---|---|
| **Header** | Should I care? | Title, one-liner, status, license, proof (screenshot / command / code) |
| **Get started** | Can I succeed? | Prerequisites, install, first command/call, expected result |
| **Learn more** | What next? | Why/boundary, capabilities, configuration/compatibility, docs/reference, help, contributing, license |

The header is the first screen. If the reader has to scroll to learn what the project is, the README
is upside down.

### 5.2 Template

````markdown
# <Project>

<One sentence: what it is, who it is for, and the problem it solves.>

<!-- Status: stable | beta | experimental | maintenance-only | deprecated. -->
<!-- Badges: only if they carry information (build, version, license, coverage). -->

<!-- APP: current screenshot or short demo. CLI: one command + real output. -->
<!-- LIBRARY: the smallest correct code example, with imports and expected output. -->

## Get started

<!-- Prerequisites first. Then the shortest path to a working result. -->

```sh
<install command>
```

```sh
<first command or call>
```

<!-- Show the expected result. If there is a UI, show it. -->

## Why this exists

<!-- 2-4 sentences: the gap, the boundary, what it deliberately does not do. -->
<!-- Link alternatives if the reader is comparing. -->

## What you can do

<!-- 3-7 outcome-oriented capabilities or tasks. Not an exhaustive feature list. -->

## Going deeper

<!-- The routing table: docs, reference, guides, examples, FAQ. -->

## Help and community

<!-- Issues, discussions, chat, support policy. Say what response to expect. -->

## Contributing

<!-- Link to CONTRIBUTING.md; one line on the best first step. -->

## License

<!-- SPDX identifier; link to LICENSE. -->
````

### 5.3 Type-specific deltas

| Block | Application | CLI | Library |
|---|---|---|---|
| Header proof | Screenshot / demo / recording | One command + output | One code example + output |
| Get started | Run/deploy (Docker, installer, hosted) | Install matrix + first command | Install + import + first call |
| Add after start | Configuration, backup/upgrade, security | Command map, config file, exit codes, completions | Compatibility, API at a glance |
| Learn more | Features, architecture, roadmap, ops docs | `--help`/man/docs/changelog links | API reference, guides, migration |
| Extra | Hosted-vs-self-hosted, telemetry | Benchmarks, shell integration | Typing, bundle size, alternatives |

### 5.4 Order rules

- **Applications:** put data-loss, security, and "not production ready" warnings above the fold. A
  reader who misses a backup warning has lost more than they gained from a feature list.
- **CLIs:** put the install matrix and first command above the feature list. The reader came to run
  something.
- **Libraries:** put compatibility above the feature list. The reader's first filter is "does this
  work in my environment?"
- **All types:** the license and the canonical docs link should be findable without scrolling to the
  bottom, even if the license section itself is last.

## 6. Writing and rendering rules

- **Lead with the reader's problem, not the project's history.** "X is a tool for Y" beats "X was
  started in 2019 when..."
- **Show, don't tell.** One real command, output, or code snippet beats three adjectives. "Blazingly
  fast" is a claim; a benchmark with a method is evidence.
- **Use concrete nouns and verbs.** Avoid "simple," "just," "simply," "easy," and "seamless." They
  tell the reader nothing and often signal that the writer has forgotten what it is like not to know.
- **Define jargon on first use.** The README is often read by people outside the project's core
  community.
- **One idea per paragraph; short paragraphs.** Use semantic linefeeds (one sentence or phrase per
  line) so diffs are readable. Keep prose within the repo's 120-character limit; Markdown tables and
  unbreakable URLs are exempt, because wrapping them breaks rendering.
- **Badges only if they carry information.** Build status, version, supported runtimes, license,
  coverage. A wall of decorative badges pushes the useful content below the fold.
- **Links: relative within the repository, absolute for external destinations.** GitHub rewrites
  relative links for the current branch; package registries and clones may not. Test both the GitHub
  rendering and the package-registry rendering.
- **Images: alt text, current UI, compressed, no secrets.** A screenshot with a real API key in it is
  a security bug. Prefer SVG for diagrams, PNG for UI.
- **Accessibility:** correct heading hierarchy, alt text, no color-only meaning, no image-only
  instructions. For CLI docs, provide an HTML version and document output structure.
- **Internationalization:** keep `README.md` as the English entry point; add `README.<lang>.md` and a
  language link row at the top. Do not let translations drift silently; link them to the same docs.
- **License:** use an SPDX identifier and link to `LICENSE`. For unlicensed code, say `UNLICENSED`
  rather than leaving it ambiguous.
- **Check the rendered output, not the source.** GitHub, npm, PyPI, crates.io, and Docker Hub render
  Markdown differently. The README is a published artifact.

## 7. Maintenance contract

A README is code-adjacent. Treat it that way:

- **Update trigger:** any change to installation, public API, supported platforms, license, or
  security posture requires a README review in the same change.
- **CI checks:** Markdown lint, link check, spelling, and — where possible — execute the code blocks
  or the quick-start script. A README example that cannot run is a bug.
- **Owner:** name an owner or use `CODEOWNERS`. Unowned docs decay silently.
- **Deprecation:** put the status and the replacement at the top, not in a footnote. Move old
  instructions to a migration guide; do not leave two contradictory install paths.
- **Budget:** expect README maintenance. The 3.6%-of-commits figure is a useful planning number, and
  installation instructions are a known churn hotspot.
- **No parallel maintenance:** link to the canonical reference instead of copying it. If a fact must
  appear in two places, make one of them generated.
- **Review cadence:** re-read the README at release boundaries, not only when someone complains. A
  quarterly link check and a quick-start run catch most rot.

## 8. Review checklist

Use behavioral questions, not "does it have a section called X?" A README can pass a template check
and still fail a reader.

**Relevance**

- [ ] Can a stranger tell what this is, who it is for, and what problem it solves from the first
      screen?
- [ ] Is the project's status (stable/beta/experimental/maintenance-only/deprecated) visible?
- [ ] Is the license visible and unambiguous?
- [ ] Does the README say what the project is *not* for, or link to alternatives, when that is a
      likely confusion?
- [ ] Is the primary audience declared (application user, CLI operator, library integrator)?

**First success**

- [ ] Are prerequisites listed before the install command?
- [ ] Is there exactly one shortest path to a working result?
- [ ] Does the reader see the expected output or result?
- [ ] Are supported platforms/runtimes/versions stated?
- [ ] If the quick start has multiple steps, is each step copy-pasteable and ordered?

**Routing**

- [ ] Is the canonical documentation or reference linked in one click?
- [ ] Is there a clear place to get help (issues, discussions, chat, support policy)?
- [ ] Is contribution linked rather than copied?
- [ ] Does the README avoid duplicating the API reference, changelog, or license text?

**Accuracy and maintenance**

- [ ] Do the commands and code examples actually run?
- [ ] Are versions, screenshots, and links current?
- [ ] Do relative links work in a clone and on the rendered repository page?
- [ ] Is there an owner and a trigger for updates?
- [ ] Are deprecations and migrations stated at the top, with a replacement path?

**Type-specific**

- [ ] Application: is there visual proof, a demo or run path, and any data-loss/security warning above
      the fold?
- [ ] CLI: is there an install matrix, a task-oriented command map, and a link to `--help`/man/docs?
- [ ] Library: is there a minimal runnable example, a compatibility statement, and an API map?

**Writing and rendering**

- [ ] Is the language concrete and free of "just/simply/easy/blazingly"?
- [ ] Are jargon and acronyms defined on first use?
- [ ] Do images have alt text, and is the UI current?
- [ ] Is the heading hierarchy correct, and does the rendered page look right on GitHub and the package
      registry?
- [ ] Is the README within the repo's line-length and formatting conventions?

**The rejection rule:** reject README changes that merely move the same words between files. Require a
named reader need and a destination. That is the rule that stops the oscillation.

## 9. Open questions

This is a first stake, so these are deliberately unresolved:

1. **One skeleton or three templates?** The current answer is one skeleton with three weightings. A
   generator could still emit type-specific starting points from the same model.
2. **What is the minimum for internal/private repositories?** The reader may already have context; the
   quick start and ownership may matter more than the pitch.
3. **Are screenshots mandatory for applications?** They are strong signals, but they are expensive to
   keep current. Maybe the rule is "visual proof if the product has a UI," with a recording as an
   acceptable substitute.
4. **How do we test examples across ecosystems?** Doctest, `mdx`/`tsx` execution, shell smoke tests,
   and containerized quick starts all work differently. We need a per-ecosystem answer, not one tool.
5. **Where is the README/docs boundary?** The Go package-documentation note has a useful table; the
   README version should reuse it rather than invent a second taxonomy.
6. **How do monorepos and package-level READMEs work?** A root README routes; package READMEs serve
   the library contract. The inheritance rules need to be explicit.
7. **How do we measure success?** Time to first successful run, questions in issues/discussions,
   bounce from the repo page, and contributor applications are all proxies. None is clean.
8. **Do we adopt Standard Readme ordering?** It is a useful library-oriented spec, but its required
   ToC, banner, and section order are heavier than the three-block model. We can borrow the license
   and install conventions without adopting the whole schema.
9. **How much "why" is enough?** One sentence in the header and two to four sentences in "Why this
   exists" is a good default, but the evidence only says "more than most projects have."
10. **What about AI-generated READMEs?** Generation is cheap; accuracy is not. The same rules apply:
    every claim must be checked, every command must run, and a plausible-sounding README that lies is
    worse than a short one that is true.

## 10. Sources

### Peer-reviewed empirical studies

- Prana, G. A. A., Treude, C., Thung, F., Atapattu, T., & Lo, D. (2019). Categorizing the content of
  GitHub README files. *Empirical Software Engineering*, 24(3), 1296–1327.
  https://doi.org/10.1007/s10664-018-9660-3 · preprint: https://arxiv.org/abs/1802.06997
- Ikeda, S., Ihara, A., Kula, R. G., & Matsumoto, K. (2018). An empirical study on README contents for
  JavaScript packages. https://arxiv.org/abs/1802.08391
- Liu, Y., Noei, E., & Lyons, K. (2022). How ReadMe files are structured in open source Java projects.
  *Information and Software Technology*, 148, 106924. https://doi.org/10.1016/j.infsof.2022.106924
- Wang, T., Wang, S., & Chen, T.-H. (2023). Study the correlation between the readme file of GitHub
  projects and their popularity. *Journal of Systems and Software*, 205, 111806.
  https://doi.org/10.1016/j.jss.2023.111806
- Qiu, H. S., Li, Y. L., Padala, S., Sarma, A., & Vasilescu, B. (2019). The signals that potential
  contributors look for when choosing open-source projects. *Proceedings of the ACM on Human-Computer
  Interaction*, 3(CSCW), Article 122. https://doi.org/10.1145/3359224
- Kamei, Y., Shimizu, K., Kashiwa, Y., Sato, R., & Ubayashi, N. (2021). An empirical analysis of the
  evolution of README files. *IPSJ Journal*, 62(4), 1076–1085. (In Japanese; English abstract.)
  https://ipsj.ixsq.nii.ac.jp/record/210665/files/IPSJ-JNL6204013.pdf
- Gao, H., Treude, C., & Zahedi, M. (2025). Adapting installation instructions in rapidly evolving
  software ecosystems. *IEEE Transactions on Software Engineering*, 51.
  https://doi.org/10.1109/TSE.2025.3552614 · preprint: https://arxiv.org/abs/2312.03250
- Uddin, G., & Robillard, M. P. (2015). How API documentation fails. *IEEE Software*, 32(4), 68–75.
  https://doi.org/10.1109/MS.2014.80
- Aghajani, E., Nagy, C., Linares-Vásquez, M., Moreno, L., Bavota, G., Lanza, M., & Shepherd, D. C.
  (2020). Software documentation: the practitioners' perspective. *ICSE 2020*, 590–601.
  https://doi.org/10.1145/3377811.3380405
- Sohan, S. M., Maurer, F., Anslow, C., & Robillard, M. P. (2017). A study of the effectiveness of
  usage examples in REST API documentation. *VL/HCC 2017*, 53–61.
  https://doi.org/10.1109/VLHCC.2017.8103450
- Fronchetti, F., Shepherd, D. C., Wiese, I., Treude, C., Gerosa, M. A., & Steinmacher, I. (2023). Do
  CONTRIBUTING files provide information about OSS newcomers' onboarding barriers? *ESEC/FSE 2023*,
  16–28. https://doi.org/10.1145/3611643.3616288
- van Loggem, B. (2014). 'Nobody reads the documentation': true or not? *Information Research*, 19(4).
  https://informationr.net/ir/19-4/isic/isic03.html
- Sampath, H., Merrick, A., & Macvean, A. (2021). Accessibility of command line interfaces.
  *CHI 2021*, Article 489. https://doi.org/10.1145/3411764.3445544

### Practitioner standards and guides

- GitHub Docs. About the repository README file.
  https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes
- Google. READMEs (Google style guide). https://google.github.io/styleguide/docguide/READMEs.html
- Standard Readme specification (Richard Littauer). https://github.com/RichardLitt/standard-readme
- Kira Oakley. Art of README. Archived at
  https://web.archive.org/web/20260615180708/https://github.com/hackergrrl/art-of-readme
- Tom Preston-Werner. Readme Driven Development (2010).
  https://tom.preston-werner.com/2010/08/23/readme-driven-development
- Peter Hilton. What to put in a README. https://hilton.org.uk/blog/readme-outline
- Make a README. https://www.makeareadme.com/
- Dan Bader. How to write a great README for your GitHub project.
  https://dbader.org/blog/write-a-great-readme-for-your-github-project
- Command Line Interface Guidelines. https://clig.dev/
- UK GDS. Writing READMEs. https://gds-way.digital.cabinet-office.gov.uk/manuals/readme-guidance.html
- Dart. Writing package pages. https://dart.dev/tools/pub/writing-package-pages

### Documentation quality and structure

- Diátaxis (Daniele Procida). https://diataxis.fr/ · map: https://diataxis.fr/map/
- Write the Docs. Documentation principles.
  https://www.writethedocs.org/guide/writing/docs-principles/
- Google OpenDocs advisor. Universal qualities.
  https://github.com/google/opendocs/blob/main/docs_advisor/part_2.md
- Bhatti, J., et al. *Docs for Developers*. https://docsfordevelopers.com/
- Google Developer Documentation Style Guide. https://developers.google.com/style

### Exemplars reviewed

- Immich: https://github.com/immich-app/immich
- Ollama: https://github.com/ollama/ollama
- uv: https://github.com/astral-sh/uv
- ripgrep: https://github.com/BurntSushi/ripgrep
- requests: https://github.com/psf/requests
- Zod: https://github.com/colinhacks/zod
