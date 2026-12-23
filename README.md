# TFM Library

A curated knowledge base on **tabular foundation models (TFMs)** — the
TabPFN family and everything around it. It keeps two things in one place,
for every research project that needs them:

1. **All the interesting literature** — every collected paper as PDF with
   a full-text extraction, plus two levels of written digest: per-paper
   summaries and a cross-paper synthesis of the whole field.
2. **All the reference repositories** — flat-text snapshots of the
   upstream implementations (TabPFN, its extensions, finetuning
   codebases, …) so that "how does the official code actually do X?" is
   always answerable with a text search, offline, against the exact code
   the papers shipped.

Scope is **strictly tabular foundation models**: the PFN/TabPFN lineage,
direct TFM competitors, and TFM variants. The owner's `Tabular Foundation
Models` Zotero collection defines the exact core paper set, including explicitly
selected studies of TFM behaviour and evaluation. Selected supporting sources
are kept separately in [`supporting-references/`](supporting-references/README.md);
they are not counted as members of the mirrored TFM collection.

The library is designed to be mounted as a **read-only folder inside
other projects**, so all of them share one consistently maintained copy.
It is edited *only* in its own checkout — never from inside a consuming
project. If you are an AI agent, read [`AGENTS.md`](AGENTS.md) before
touching anything.

---

<a id="commands"></a>

## The commands that matter

Almost everything you type is one of two jobs: **changing this library**,
or **getting those changes into the projects that use it**. Both are run
from *this* repository's own checkout.

One command per block — **Windows PowerShell has no `&&`**, so chaining
with it is a parser error.

### A — Update this library

**Add a paper.** Put it in the Zotero `Tabular Foundation Models`
collection first; that collection defines what belongs here. This files
the PDF, extracts the text, and leaves `TODO(new-paper)` placeholders
where the prose has to be written by hand:

```bash
python scripts/papers/new_paper.py --zotero ZOTERO_ITEM_KEY
```

**Refresh the code dumps** in `repositories/` from upstream:

```bash
python scripts/dumps/refresh_repositories.py
```

**Check everything before committing** — paper coverage, links, anchors,
chronology, leftover placeholders, project-specific leakage, and whether
every cited code symbol still exists in the dumps:

```bash
python scripts/maintain.py --check-only
```

**Commit and push.** The pre-commit hook re-runs the fast checks and
refuses the commit while anything is broken:

```bash
git add -A
```

```bash
git commit -m "Describe the change"
```

```bash
git push
```

### B — Push the update out to the projects that use it

A consuming project is pinned to one exact commit, so it sees **nothing**
new until that pin moves.

**Push this library first** (the last step of A). The pin is a commit id
that has to exist on the remote, or a collaborator's `git submodule
update --init` cannot fetch it. `propagate_to_downstream.py` refuses to
run with uncommitted or unpushed work here for exactly that reason.

**See the plan** — which projects on disk embed this library, and what
each one would move from and to:

```bash
python scripts/propagate_to_downstream.py --dry-run
```

**Apply it.** Checks out this library's exact `HEAD` in every project it
found, commits *only* the submodule path so unrelated work in progress is
never swept in, and pushes each project:

```bash
python scripts/propagate_to_downstream.py --push
```

Leave off `--push` to commit each pin but review before publishing.

To move a single project's pin by hand instead — from inside *that*
project, not from here — see
[Update it to the latest version](#2-update-it-to-the-latest-version).

Everything else — setup, the read-only rule, Zotero, and what each folder
and script is for — is below.

---

<a id="update"></a>

## Using this library in a project

It is embedded as a **git submodule**, so a project always sees one exact,
pinned commit of the literature — which is what keeps a result reproducible
against the sources as they were when it was produced.

Run everything below **in the consuming project** (CreditPFN, CreditICL,
…), never inside the `tfm-library/` folder. One command per line:
**Windows PowerShell has no `&&`**, so chaining with `&&` is a parser
error.

### 1. Add it to a new project

```bash
git submodule add https://github.com/andreasgoethals/TFM_Library.git tfm-library
```

```bash
git commit -m "Add tfm-library as read-only submodule"
```

Then, optionally, create your project's notes file (the one file you are
allowed to add inside the folder — see [the read-only rule](#the-read-only-rule)):

```bash
Copy-Item tfm-library\PROJECT_SPECIFIC.template.md tfm-library\PROJECT_SPECIFIC.md
```

### 2. Update it to the latest version

Already in the project and you want the newest literature. Read
[`CHANGELOG.md`](CHANGELOG.md) first to see what changed, then run these
three, in order:

```bash
git submodule update --remote tfm-library
```

```bash
git add tfm-library
```

```bash
git commit -m "Bump tfm-library pin"
```

The first command only moves the working tree; **the new pin is not
recorded until you `git add` and commit.** Between the two,
`git submodule status` shows a leading `+` — that is normal, not an error.

<details>
<summary>Other things you may need</summary>

PowerShell one-liner for the update (uses `;` and `if ($?)`, not `&&`):

```bash
git submodule update --remote tfm-library; if ($?) { git add tfm-library; git commit -m "Bump tfm-library pin" }
```

After a fresh clone of a consuming project, the folder is empty until you
populate it:

```bash
git submodule update --init
```

Check which commit a project is pinned to:

```bash
git submodule status
```

</details>

<a id="the-read-only-rule"></a>

### The read-only rule

Inside a consuming project, `tfm-library/` is **read-only**. Never edit,
add, move, or delete anything in it — a change there is not tracked by
the consuming project's history and is lost the moment the pin moves.
Corrections go to this repository's own checkout and flow back down.

The single exception: a project may create **`PROJECT_SPECIFIC.md`**
inside the folder, by copying `PROJECT_SPECIFIC.template.md`. That
filename is gitignored by the library, so it never dirties the
submodule's status and can never be pushed upstream. All project-specific
notes about this literature belong there, following the rules in the
template.

### Where to look for what

- *"I want to understand the field"* → read `SYNTHESIS.md` top to bottom.
- *"What did paper X actually do?"* → `SUMMARIES.md`, or grep the full
  text in `papers/text/<year>/`.
- *"How does the official implementation handle Y?"* → `REPOSITORIES.md`
  to pick the right dump, then grep `repositories/*.txt` by symbol name.

---

## Zotero — the upstream of this library

Each paper has one filed PDF and a matching text extraction. The collection
also contains a publisher’s HTML-only [TabPFN-4 report](SUMMARIES.md#tabpfn-4-preview).
The [online report registry](papers/web_sources.json) keeps its source, date
and citation key separate from the paper count. The sync check flags a new
PDF for that record, a missing paper attachment or any unregistered webpage.


The papers here are not collected ad hoc. They are the contents of **one
Zotero collection**, `08. Tabular Foundation Models`, mirrored onto disk.
Zotero decides *what* is in scope; this repository decides *how* it is
written up.

That means the answer to "should this paper be in the library?" is never
a judgement call made here — it is a question about whether the owner put
it in that collection.

### One-time setup

Turn on Zotero's local API: **Settings → Advanced → "Allow other
applications on this computer to communicate with Zotero"**. Everything
below then works while Zotero is running, with no key and no account:

```bash
curl http://localhost:23119/api/users/0/collections
```

Writing to Zotero additionally needs an API key from
[zotero.org/settings/keys](https://www.zotero.org/settings/keys), kept in
the `ZOTERO_API_KEY` environment variable. **Never put it in a file in
this repository — this repository is public.**

### Adding a paper, starting from Zotero

1. Add it to `08. Tabular Foundation Models` in Zotero, with the PDF
   attached and its metadata filled in (DOI or arXiv ID at minimum).
2. Copy the item key (right-click → *Export Item…*, or read it from the
   API) and run:

   ```bash
   python scripts/papers/new_paper.py --zotero VGNJPZAJ
   ```

   Title, authors, date and the PDF all come **from the Zotero item** —
   no retyping, and nothing re-derived from the PDF's first page, which
   is where wrong author lists come from. It refuses outright if the item
   is not in the mirrored collection, so the scope rule is enforced by
   the tool rather than by memory. Passing a plain PDF path still works
   and falls back to the arXiv API.
3. Write the prose. `check_docs.py` fails while a scaffold is unfinished.
4. `python scripts/checks/check_zotero_sync.py` — both sides should now
   report the same count and match one-for-one.

### Keeping the two in step

```bash
python scripts/checks/check_zotero_sync.py
```

It queries the **live Local API**, paginates collections/items/attachments,
and compares the collection against `papers/` using normalised titles.
It reports missing or extra papers, multiple items matched to one PDF,
filing-date discrepancies, missing authors or identifiers, broken PDF
attachments, and missing text extractions. Linked and stored PDFs are both
resolved through Zotero's file-URL endpoint. It is **read-only on both
sides** and never opens SQLite, moves a file, or edits a Zotero item.
Zotero must be running with its Local API enabled; an unavailable API
causes an explicit error instead of a potentially stale database fallback.

Three things worth knowing about how it behaves:

- **It matches the collection by name substring**, not by number. The
  numeric prefixes are sort keys and get renumbered; `"Tabular Foundation
  Models"` is stable.
- **It ignores trashed items.** Zotero keeps collection membership until
  the trash is emptied, so without that filter a paper you deliberately
  deleted is reported forever as "missing from `papers/`".
- **It distinguishes publication dates from filed-version dates.** When
  an extracted arXiv banner confirms the file's year/month, a different
  Zotero publication date is informational. Without that version evidence,
  a year disagreement remains a reported issue for review.

A divergence is a **report, not a repair** — decide which side is wrong
and fix that side by hand. Nothing here deletes a paper to make two
numbers agree.

### Don't read `zotero.sqlite` while Zotero is running

It lags the running application by an unbounded amount: it has been seen
reporting 26 collections while the live API reported 16, because the
deletions were still inside an open transaction. Use the local API. If the Local API is unavailable, reopen Zotero and rerun the check. The checker has no SQLite fallback.

---

# What is in here, folder by folder

## Root — the documents

Everything a reader consumes directly. The three shared documents are
**project-neutral by contract**: they describe the literature, never any
one project's pipeline. Project-specific notes live in that project's own
`PROJECT_SPECIFIC.md`.

| File | What it is |
|---|---|
| [`SYNTHESIS.md`](SYNTHESIS.md) | **Start here.** The cross-paper synthesis of the TFM paradigm: lineage timeline (PFNs → TabPFN v1/v2/2.5/3 → scaling / adaptation / extensions), the choice of prior, architecture and adaptation method, recurring weaknesses, where the papers disagree with each other, and open frontiers. It contains no per-paper summaries — those are in `SUMMARIES.md`. |
| [`SUMMARIES.md`](SUMMARIES.md) | **The complete per-paper reference.** One summary per paper, chronological: venue, where it fits, what it contains, strengths, limitations. Opens with an overview table of all papers. |
| [`REPOSITORIES.md`](REPOSITORIES.md) | The guide to the code dumps: what each one is, why it is kept, and what to grep for when building on it. |
| [`CHANGELOG.md`](CHANGELOG.md) | Human-readable log of library updates, newest first, one dated section per day. Read it before moving a project's pin. |
| [`AGENTS.md`](AGENTS.md) | The contract for AI agents. Which side of the read-only boundary you are on, and the rules for each side. |
| [`PROJECT_SPECIFIC.template.md`](PROJECT_SPECIFIC.template.md) | Template a consuming project copies to `PROJECT_SPECIFIC.md` for its own notes. Gitignored here under that name. |
| [`pyproject.toml`](pyproject.toml) and [`uv.lock`](uv.lock) | Locked maintenance tools. Packaging is disabled. [`requirements.txt`](requirements.txt) lists the direct dependencies for legacy callers. |

## `papers/` — the literature

PDFs foldered by year and prefixed with the **release month**, so the
filesystem sorts chronologically and cannot disagree with the documents:

```
papers/<year>/<MM>_Author_et_al._Title.pdf
papers/text/<year>/<MM>_Author_et_al._Title.txt
```

`papers/text/` mirrors the PDF tree exactly, one UTF-8 extraction per
paper, so an agent can grep the full text of any paper without PDF
tooling. **Never hand-edit those** — they are generated, and a manual fix
is lost on the next extraction.

Naming: underscores, no spaces or commas; `Author_and_Author` for two
authors, `Author_et_al.` for three or more; names ASCII-folded
(`Müller` → `Muller`).

## `repositories/` — the code dumps

Flat-text snapshots of upstream implementations, one `.txt` per
repository, made with [`gitingest`](https://github.com/cyclotruc/gitingest).
This is what makes "what does the official code actually do" answerable
offline against the exact code a paper shipped.
[`REPOSITORIES.md`](REPOSITORIES.md) describes every one of them; one
deserves mention here because of its size:

- **`TabPFN Wide.txt`** (~366 MB) exceeds GitHub's file limit and is
  **gitignored**. Regenerate it locally with
  `python scripts/dumps/refresh_repositories.py --only "TabPFN Wide.txt"`.

VSC documentation, cluster usage guides and Slurm examples are maintained in the
separate [VSC Library](https://github.com/andreasgoethals/VSC_Library). Mount it
as `vsc-library/` alongside this library in a consuming project; keep that
project's VSC instructions in its own `docs/VSC.md`.

Cite these dumps **by symbol name, never by line number** — a refresh
moves every line by thousands.

## `scripts/` — the maintenance tools

The maintenance tools use Python 3.14, Git and uv. Packaging is disabled.
Consumers can read the library without installing any dependencies. Use a
separate external environment per checkout. On a managed workstation, run
these commands from the standalone repository root in PowerShell.

```powershell
$paths = project-uv paths | ConvertFrom-Json
$work = $paths.PROJECT_WORK_DIR
if ($LASTEXITCODE -or !$work) { throw 'Check the checkout registration' }
project-uv sync --locked --python 3.14
if ($LASTEXITCODE) { throw 'Locked sync failed' }
$env:UV_PROJECT_ENVIRONMENT = Join-Path $work '.venv'
$env:UV_CACHE_DIR = $paths.UV_CACHE_DIR
$env:UV_LINK_MODE = 'copy'
$env:PYTHONDONTWRITEBYTECODE = '1'
$env:TEMP = $env:TMP = Join-Path $work 'temp'
& "$env:UV_PROJECT_ENVIRONMENT\Scripts\Activate.ps1"
```

Without the workstation launcher, set `UV_PROJECT_ENVIRONMENT` to a unique
external path, set `UV_LINK_MODE=copy`, run `uv sync --locked --python 3.14`
and activate that environment. The optional Git hook also checks for a
registered interpreter before falling back to local or active Python.

Run the Python commands below in that shell. For a single offline check,
`uv run --locked python -B scripts/maintain.py --check-only --only docs`
uses the same environment. Keep the lock with its manifest when restoring a
revision. The legacy direct pins in `requirements.txt` omit transitive dependencies.

### The two you actually run

| File | What it does |
|---|---|
| `scripts/maintain.py` | **The one command.** Runs every stage and prints one consolidated report: fill in missing text extractions, check document consistency, check cited symbols, check against Zotero, check for newer arXiv versions, re-dump the repositories. |
| `scripts/propagate_to_downstream.py` | Pushes this commit out to every project on disk that embeds the library, moving each one's submodule pin. This folder is the ground truth. |

```bash
python scripts/maintain.py                     # full sweep
python scripts/maintain.py --check-only        # change nothing, just report
python scripts/maintain.py --skip repos        # skip the slow dump refresh
python scripts/maintain.py --only zotero       # a single stage
```

`propagate_to_downstream.py` refuses to run when this repository is dirty
or has unpushed commits, because a pin must exist on `origin` or a
collaborator's `git submodule update --init` cannot fetch it. It commits
**only** the submodule path, so unrelated work in a consuming project is
never swept into the bump, and it never pushes downstream unless asked.

```bash
python scripts/propagate_to_downstream.py --dry-run   # show the plan
python scripts/propagate_to_downstream.py             # update + commit locally
python scripts/propagate_to_downstream.py --push      # also push each project
```

### `scripts/papers/` — adding and extracting papers

| File | What it does |
|---|---|
| `new_paper.py` | Files a downloaded PDF under the house naming rule, extracts its text, and inserts **placeholders** for the summary entry, overview row, timeline row and changelog line — each in the right chronological slot. It writes no prose: that is the actual work, and an auto-written summary nobody notices is worse than none. |
| `extract_paper_text.py` | PDF → `papers/text/<year>/<same-name>.txt`. Strips control bytes and the line-number gutters that ICLR/NeurIPS templates print, so the result stays greppable. |

```bash
python scripts/papers/new_paper.py ~/Downloads/2607.27546v1.pdf
python scripts/papers/new_paper.py paper.pdf --dry-run   # decide nothing
python scripts/papers/extract_paper_text.py --all        # fill in missing or stale (PDF replaced) text
python scripts/papers/extract_paper_text.py --check      # report missing/stale text, write nothing
```

Placeholders read `TODO(new-paper)` and `check_docs.py` fails while any of
them survives, so a half-finished paper cannot be committed by accident.

### `scripts/checks/` — is everything still consistent?

The four audit scripts are **read-only** and exit non-zero when something is wrong, so
they compose with `maintain.py` and with the pre-commit hook.

| File | What it verifies |
|---|---|
| `check_docs.py` | Every paper has a text extraction, a summary entry, an overview row and a timeline row, with counts agreeing; every summary carries all four house sections; the sequences are chronological; every relative link and `#anchor` resolves; the changelog is newest-first with no duplicate or future dates; the shared documents name no consuming project; no unfinished scaffolds remain. |
| `check_symbols.py` | Every code symbol cited in the documents still exists in the dump it is cited against — the check AGENTS.md rule 5 asks for after a refresh. Also flags any `` `dump.txt:1234` `` line-number citation. |
| `check_zotero_sync.py` | Compares all live TFM collection references with library PDFs through the Local API: title-based presence, duplicate matches, version-aware filing dates, missing authors/identifiers, attachment health and extraction parity. Never reads SQLite or writes to Zotero. |
| `check_paper_versions.py` | Asks arXiv whether a newer version exists than the PDF on disk. Never downloads anything — replacing a paper can change its year folder and month prefix, and the summaries may quote version-specific numbers, so it stays a manual decision. |

```bash
python scripts/checks/check_docs.py
python scripts/checks/check_symbols.py --verbose
python scripts/checks/check_zotero_sync.py --collection "Tabular Foundation Models"
python scripts/checks/check_paper_versions.py
```

`test_check_zotero_sync.py` exercises pagination, collection selection,
trash filtering, attachment resolution, missing/duplicate papers, version
dates and API failures using local fixtures and mocks; it does not contact
Zotero:

```bash
python -m unittest discover -s scripts/checks -p "test_*.py"
```

### `scripts/dumps/` — refreshing the code snapshots

| File | What it does |
|---|---|
| `refresh_repositories.py` | Overwrites every `repositories/*.txt` with a fresh `gitingest` dump of its upstream source, under the same filename so existing greps keep resolving. Atomic (temp file + swap), with per-repository include/exclude filters and a shrink guard that refuses a new dump smaller than half the old one. |

```bash
python scripts/dumps/refresh_repositories.py
python scripts/dumps/refresh_repositories.py --only NanoTabPFN
```

The default refresh includes Ning et al.'s test-time-compute implementation,
documented in the [repository guide](REPOSITORIES.md#test-time-compute-code).
To update only that snapshot:

```bash
python scripts/dumps/refresh_repositories.py --only "Test-Time Compute for Tabular Foundation Models.txt"
```

The additional `external` maintenance stage refreshes `TabForestPFN.txt`,
`TabPFN Docs.txt` and `Huggingface TabPFN.txt` automatically. It resolves a
source-only Git tree for TabForestPFN, the complete official Markdown export
for docs, and immutable revisions for both model cards. No model weights or
archived experiment results are downloaded. To run only this stage:

```bash
python scripts/maintain.py --only external
```

The ordinary repository refresher labels these three files as handled by the
external stage. Preserve shrink guards: a substantial reduction requires
review before an explicit `--force-shrink` retry.

### `scripts/hooks/` — catching mistakes before they are committed

| File | What it does |
|---|---|
| `pre-commit` | Runs `check_docs.py` on every commit, and `check_symbols.py` when a document or a dump is staged. Offline only — nothing here touches the network. |
| `install.py` | Points git at this folder via `core.hooksPath`, so the hook itself stays under version control instead of hiding in `.git/hooks/`. |

```bash
python scripts/hooks/install.py
python scripts/hooks/install.py --status
python scripts/hooks/install.py --uninstall
```

Bypass a single commit with `git commit --no-verify`.

### `scripts/lib/` — shared internals

| File | What it is |
|---|---|
| `library.py` | Everything more than one script needs to know about the shape of this repository: where the papers and documents live, how to build the house filename from author/month/title, how to read the arXiv banner out of a paper, and how GitHub slugifies a heading. It exists so the scripts cannot drift apart in how they answer those questions — two of them once implemented the slug rule differently, and the wrong one reported twelve valid anchors as broken. |

Not run directly.

---

## Consuming projects

| Project | Mountpoint | Since | Angle |
|---|---|---|---|
| [CreditPFN](https://github.com/andreasgoethals/CreditPFN) | `tfm-library/` | 2026-07 | Real-data **continued pretraining** of TabPFN on a credit corpus (PD + LGD) |
| [CreditICL](https://github.com/andreasgoethals/CreditICL) | `tfm-library/` | 2026-08 | **Pretraining-prior design**: can domain knowledge be encoded in the synthetic prior? Built on TabICL, whose prior generator is open |

CreditPFN adapts a pretrained model with real data, as discussed in
[Adaptation](SYNTHESIS.md#adaptation). CreditICL changes the synthetic training
distribution, as discussed in [Priors and data](SYNTHESIS.md#priors-and-data).

This repository is **public**.

---

## Contents

| Path | What you'll find |
|---|---|
| [`SYNTHESIS.md`](SYNTHESIS.md) | The cross-paper synthesis of the field — start here. |
| [`SUMMARIES.md`](SUMMARIES.md) | Per-paper summaries, chronological, with an overview table. |
| [`REPOSITORIES.md`](REPOSITORIES.md) | Guide to the code dumps: what each is and what to grep for. |
| [`CHANGELOG.md`](CHANGELOG.md) | Update log, newest first — read before bumping a pin. |
| [`AGENTS.md`](AGENTS.md) | Rules for AI agents, on either side of the read-only boundary. |
| [`PROJECT_SPECIFIC.template.md`](PROJECT_SPECIFIC.template.md) | Template for a consuming project's own notes. |
| [`requirements.txt`](requirements.txt) | Dependencies of the maintenance scripts. |
| [`papers/`](papers/) | PDFs as `<year>/<MM>_Author_et_al._Title.pdf`. |
| [`papers/text/`](papers/text/) | Full-text extractions, mirroring the PDF tree. |
| [`repositories/`](repositories/) | Flat-text code snapshots of the upstream implementations. |
| [`scripts/maintain.py`](scripts/maintain.py) | Run every check and refresh; one report. |
| [`scripts/propagate_to_downstream.py`](scripts/propagate_to_downstream.py) | Move every downstream project's pin to this commit. |
| [`scripts/papers/`](scripts/papers/) | File a new paper; extract PDF text. |
| [`scripts/checks/`](scripts/checks/) | Document, symbol, Zotero and arXiv-version checks. |
| [`scripts/dumps/`](scripts/dumps/) | Re-snapshot the upstream repositories. |
| [`scripts/hooks/`](scripts/hooks/) | The pre-commit hook and its installer. |
| [`scripts/lib/`](scripts/lib/) | Shared helpers the scripts import. |

## Shared Literature workspace

This independent repository can also live under the local `0. Literature`
workspace alongside other libraries. Its Git history and remote remain separate.
The shared entry points are `scripts/maintain.py` and
`scripts/propagate_to_downstream.py`; source-specific stages and identity are
defined in `scripts/library.json`. Both commands work in an independent clone.

From the parent workspace, `python scripts/maintain.py` runs libraries in
parallel. `python scripts/propagate_to_downstream.py --dry-run` previews updates
to existing consumer registrations under Projects; `--push` explicitly publishes
pin-only updates. Libraries are independent opt-ins, never an all-or-nothing bundle.
Pending registrations and unrelated consumer work must be preserved.
