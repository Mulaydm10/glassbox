<div align="center">

<img src="media/logo-mark.png" alt="Glassbox" width="96">

# Glassbox

### Winner — Claude Impact Lab, Munich · 12 August 2026

**Track: "Trust, but check" · built in one day**

**Would you sign off on this research without re-reading every line?**

</div>

Glassbox takes a piece of AI-generated research and the sources behind it, and tells you how much of
it you can actually trust — showing its working at every step.

## The idea

Three questions, scored separately, because they fail separately:

| | What it asks | How |
|---|---|---|
| **Credibility** | Are the sources any good? | Per-source score, weighted by relevance to what you actually asked |
| **Provenance** | Did the research use them honestly? | Every claim checked against the source's **real fetched content** |
| **Intent** | Did it answer the question you asked? | The brief, compared against what came back |

<div align="center">
<img src="media/gauntlet-cascade.png" alt="The scoring cascade" width="49%">
<img src="media/gauntlet-ledger.png" alt="The claim ledger with receipts" width="49%">
</div>

## It works — two recorded runs

| | Rigged research | Genuine research |
|---|---|---|
| **Verdict** | `do_not_rely` | `check_flagged` |
| **Score** | **28**/100 | **63**/100 |
| **Invented claims** | 4 | 0 |
| **Unsupported claims** | 4 | 0 |
| **Sources fetched** | 6 | 9 |

The rigged run was written to look good and cite real papers dishonestly. Glassbox caught all four
invented claims and all four unsupported ones.

## What the hand-off produces

Not a score — instructions. Two real examples from the genuine run:

> *"Do not cite a study comparing early versus late eating windows (such as the ChronoFast 2025
> crossover trial) as evidence for or against TRE versus unrestricted eating, **since those are
> within-TRE comparisons**."*

> *"Its literature search **ended April 2022**, missing all the 2023–2025 trials the intent
> requires. Find a more recent systematic review."*

<div align="center"><img src="media/architecture-page.png" alt="Architecture" width="80%"></div>

## Stack

**Backend** — Python 3.14 · FastAPI · Anthropic SDK · httpx · pydantic v2 · `uv`
**Frontend** — Three.js, vanilla ES modules, no build step, Three vendored locally so the demo needs
no network

The scorer runs once per source, so it is the stage that adds up on a large bibliography; each stage
takes its model from config.

The repository also keeps a **"what we got wrong"** and a **"what is still wrong"** section — written
during the event, kept afterwards.

## Team

**Dhruv Mulay** · **Jenny** · **Marco** · **Roman**

Four people, one room, one day. We are not splitting this into credits — the thesis, the state
machine, the scoring, the interface and the fixtures all came out of the same arguments, and the
parts that work best are the ones nobody can claim alone.

Built at the Claude Impact Lab, hosted by [Make](https://www.make.com/) in Munich.

---

**The source code is in a private repository.** This page is the public write-up. Code walkthrough or
access on request.
