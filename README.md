# VibeMatch: Music Recommender Simulation

## Project Summary

**Original project (Modules 1–3): Music Recommender Simulation.** The original goal was to build a transparent content-based recommender that ranks a small song catalog from a listener's genre, mood, and audio-feature preferences. Its baseline capabilities include scoring songs, explaining score contributions, and comparing recommendations across ordinary and adversarial sample profiles.

VibeMatch extends that baseline with retrieval-grounded explanations, an agentic review loop, bias checks, and reliability metrics. It matters because it makes recommendation choices inspectable: users can see what drove a result and when the system has weak evidence. The system is deterministic and runs locally; it does not call an LLM or require an API key.

## Architecture Overview

See the [Mermaid system diagram](diagrams/system_diagram.mmd). The CLI loads song data and selects a predefined profile, then either sends it directly to the scorer or starts the recommendation agent. The agent ranks songs, retrieves relevant passages from the knowledge base, validates explanation claims, checks for bias, and scores reliability; it can retry with a different scoring mode or diversity setting. The evaluator compares the first and final attempts across profiles, while humans inspect the recommendations and evaluation report. Automated tests exercise the scoring, retrieval, validation, and agent behavior. A saved agent action trace and RAG before/after note are in [ai_interactions.md](ai_interactions.md).

## How The System Works

Songs in `data/songs.csv` contain labels and audio features, including genre, mood, energy, tempo, valence, danceability, acousticness, popularity, release decade, mood tags, instrumentalness, and speechiness. A listener profile may provide any subset of these preferences.

The default `balanced` strategy awards 30 points for an exact genre match and 30 for an exact mood match. Mood tags and supplied numeric features contribute additional points; numeric similarity decreases with distance from the requested value and is clamped at zero. Other scoring strategies change the relative weights. Optional diversity re-ranking penalizes repeated artists and genres. Scores are used to sort the catalog and return the requested top `k` songs.

The ordinary CLI ranks the selected profile directly. Add `--agent` to run the integrated plan, rank, retrieve, validate, critique, and revise workflow. Use `--evaluate` to compare baseline and agent reliability and recommendation metrics across profiles. Details of the retrieval, guardrails, reliability score, and evaluation are in [Agentic Loop, Grounded Explanations, and Reliability](#agentic-loop-grounded-explanations-and-reliability).

### Potential Biases

Genre and mood have equal weights, but exact-label matching may still rank a song below its actual similarity: a different genre label gets no genre points even when the song is stylistically close, and a mood-only match can lose to a genre-only match when numeric scores differ. The small catalog and fixed weights may also overrepresent the genres and moods that appear most often. Feedback and a more diverse catalog can help reveal these effects.

---

## Getting Started

### Requirements

Python 3.10 or newer. The recommender and knowledge base run locally and need no API key.

### Setup

1. From the project root, create and activate a virtual environment.

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

3. Run the baseline recommender, the agent, or the evaluator:

```bash
python -m src.main                            # baseline ranking, all profiles
python -m src.main --agent --profile conflicting  # integrated agent and RAG flow
python -m src.main --evaluate                 # baseline vs agent evaluation
python -m src.main --mode energy-focused      # choose a scoring strategy
python -m src.main --mode all --profile lofi  # compare strategies for one profile
python -m src.main --diverse                  # penalize repeated artists / genres
python -m src.main --list-modes               # describe the scoring modes
python -m src.main -k 3                       # change how many songs are shown
```

`--profile` matches any part of a profile name, ignoring case. Agent runs write a DEBUG log to `logs/recommender.log`; pass `-v` to also show the agent's INFO log in the terminal.

4. Run the test suite:

```bash
python -m pytest -q
```

The CLI selects among predefined profiles in `src/main.py`; `--profile` matches part of a profile name. The Python recommender and agent APIs can also be called with a preference mapping. Agent runs write a DEBUG log to `logs/recommender.log`; pass `-v` to show the agent's INFO log in the terminal.

---

## Sample Interactions

These are current CLI runs; profile names select example inputs defined in `src/main.py`.

### Baseline: High-Energy Pop

**Input:** `--profile "High-Energy Pop" -k 1` selects pop, happy, high-energy preferences.

```text
$ python -m src.main --profile "High-Energy Pop" -k 1
Sunrise City — Neon Echo | pop / happy | score 97.97
Genre +30; mood +30; energy +7.8; tempo +7.7; valence +7.7;
danceability +7.5; acousticness +7.4
```

### Agent: Conflicting Preferences

**Input:** `--profile conflicting` selects classical/melancholic labels alongside energy 0.95 and tempo 160.

```text
$ python -m src.main --agent --profile conflicting
Critique: label_over_sound; trying switch_mode:energy-focused
Accepted revision: reliability 0.56 -> 0.73
Final #1: Iron Horizon | reliability 0.73 (medium)
All 5 grounded explanations passed validation.
```

### Guardrail: Unknown Labels

**Input:** `--profile "Unknown Labels"` requests k-pop, sad, and energy 0.9, but the catalog has no k-pop or sad labels.

```text
$ python -m src.main --agent --profile "Unknown Labels"
Warnings: genre 'k-pop' and mood 'sad' are not in the catalog
Result: recommendations use the matching energy preference only
Reliability: 0.00 (low); weak_matches and unknown_label flags reported
```

## Design Decisions

- **Deterministic scoring:** fixed weights and explicit score breakdowns make rankings repeatable and easy to debug, at the cost of not learning from listening history.
- **Local retrieval and templates:** curated knowledge-base passages provide context for explanations. Templated text is less flexible than an LLM, but claims can be checked against score math and source citations.
- **Constrained agent actions:** the agent can switch among known scoring modes or enable diversity; it keeps a revision only when reliability improves or the targeted issue is resolved within a small tolerance.
- **Small, inspectable scope:** an 18-song catalog and hand-written profiles make experiments easy to understand, but do not represent real-world music diversity or user preferences.
- **Retrieval improvement:** genre retrieval is restricted to the recommended song's own genre, then the explanation validator checks that citation. Earlier shared-topic retrieval could cite the hip-hop passage for Gym Hero (a pop song) because both documents mentioned speechiness; the current behavior cites `genre-pop` instead. `tests/test_agent.py` covers this case.

## Testing Summary

`python -m pytest -q` passes 46 tests. Coverage includes scoring and ranking, data parsing, retrieval, explanation citations and validation, bias detection, reliability calculations, agent revisions, and error handling. The current CLI examples also confirm a clear baseline match, an accepted agent revision, and low-confidence behavior for unknown labels.

Manual spot-checks below compare current CLI results with the stated profile intent; they are illustrative, not a user study.

| Test input | Evaluation criteria | Result |
|---|---|---|
| High-Energy Pop: pop, happy, energy 0.85 | Top pick should match the requested labels and its score reasons should support the ranking. | Pass: Sunrise City is #1 at 97.97 with both label matches and close audio-feature scores. |
| Conflicting: classical, melancholic, energy 0.95 | Agent should detect when labels conflict with the requested sound and only keep a justified revision. | Pass with caveat: detected `label_over_sound`, switched to energy-focused, and selected Iron Horizon; reliability rose from 0.56 to 0.73. |
| Unknown Labels: k-pop, sad, energy 0.9 | Do not imply unsupported labels matched; signal weak evidence. | Guardrail pass, recommendation quality fail: warns that both labels are absent and reports 0.00 reliability, but still fills the list using energy matches. |

One thing that did not work as a fix was a temporary weight-only change: it rearranged some middle ranks but left the conflicting profile's top pick unchanged, and the changed weights invalidated baseline expectation tests. I reverted that experiment. In this environment the bare `pytest` command also failed to import the local `src` package; `python -m pytest -q` works reliably. Passing tests establish implementation behavior, not that listeners will like the recommendations.

## Reflection

This project taught me that a recommender can follow its scoring rules perfectly and still produce a result that conflicts with the user's intent. Edge-case tests exposed assumptions in the weights, while evaluation showed the difference between a correct implementation and a useful recommendation. The system's responsible-AI collaboration reflection and limitations are documented in the [model card](model_card.md).

## Portfolio

**Code:** [VibeMatch on GitHub](https://github.com/arachne-debug/applied-ai-system-project)

**What this project says about me as an AI engineer:** I value inspectable systems and test claims against actual behavior. I look beyond whether an algorithm runs to ask whose preferences it serves, how it fails, and whether a proposed fix improves the whole system.

**Presentation:** [Six-minute walkthrough outline](presentation_outline.md)

## Baseline Output Archive

The detailed tables below preserve the original baseline CLI examples. They were captured before advanced profiles and the current table formatting; their balanced-mode scores remain useful for comparison with the current examples above.

<details>
<summary>Show the original baseline recommendation tables</summary>

### Standard profiles

#### High-Energy Pop

```text
============================================================
 High-Energy Pop: top 5
 Profile: genre='pop', mood='happy', energy=0.85, tempo_bpm=125, valence=0.8, danceability=0.85, acousticness=0.1
============================================================

1. Sunrise City — Neon Echo (pop, happy)
   Score: 97.97
     • Genre match (+30)
     • Mood match (+30)
     • Energy similarity (+7.8)
     • Tempo Bpm similarity (+7.7)
     • Valence similarity (+7.7)
     • Danceability similarity (+7.5)
     • Acousticness similarity (+7.4)

2. Gym Hero — Max Pulse (pop, intense)
   Score: 68.13
     • Genre match (+30)
     • Energy similarity (+7.4)
     • Tempo Bpm similarity (+7.7)
     • Valence similarity (+7.8)
     • Danceability similarity (+7.8)
     • Acousticness similarity (+7.6)

3. Rooftop Lights — Indigo Parade (indie pop, happy)
   Score: 66.91
     • Mood match (+30)
     • Energy similarity (+7.3)
     • Tempo Bpm similarity (+8.0)
     • Valence similarity (+7.9)
     • Danceability similarity (+7.8)
     • Acousticness similarity (+6.0)

4. Electric Bloom — Prism Current (electronic, energetic)
   Score: 38.89
     • Energy similarity (+7.9)
     • Tempo Bpm similarity (+7.5)
     • Valence similarity (+7.7)
     • Danceability similarity (+7.9)
     • Acousticness similarity (+7.9)

5. Concrete Pulse — Metro Verse (hip-hop, intense)
   Score: 37.61
     • Energy similarity (+7.8)
     • Tempo Bpm similarity (+7.8)
     • Valence similarity (+6.7)
     • Danceability similarity (+7.4)
     • Acousticness similarity (+7.8)

============================================================
```

#### Chill Lofi

```text
============================================================
 Chill Lofi: top 5
 Profile: genre='lofi', mood='chill', energy=0.38, tempo_bpm=75, acousticness=0.8
============================================================

1. Library Rain — Paper Lanterns (lofi, chill)
   Score: 83.13
     • Genre match (+30)
     • Mood match (+30)
     • Energy similarity (+7.8)
     • Tempo Bpm similarity (+7.8)
     • Acousticness similarity (+7.5)

2. Midnight Coding — LoRoom (lofi, chill)
   Score: 82.81
     • Genre match (+30)
     • Mood match (+30)
     • Energy similarity (+7.7)
     • Tempo Bpm similarity (+7.8)
     • Acousticness similarity (+7.3)

3. Focus Flow — LoRoom (lofi, focused)
   Score: 53.43
     • Genre match (+30)
     • Energy similarity (+7.8)
     • Tempo Bpm similarity (+7.8)
     • Acousticness similarity (+7.8)

4. Spacewalk Thoughts — Orbit Bloom (ambient, chill)
   Score: 51.49
     • Mood match (+30)
     • Energy similarity (+7.2)
     • Tempo Bpm similarity (+7.2)
     • Acousticness similarity (+7.0)

5. Coffee Shop Stories — Slow Stereo (jazz, relaxed)
   Score: 22.45
     • Energy similarity (+7.9)
     • Tempo Bpm similarity (+7.2)
     • Acousticness similarity (+7.3)

============================================================
```

#### Deep Intense Rock

```text
============================================================
 Deep Intense Rock: top 5
 Profile: genre='rock', mood='intense', energy=0.92, tempo_bpm=150, valence=0.45, acousticness=0.05
============================================================

1. Storm Runner — Voltline (rock, intense)
   Score: 91.18
     • Genre match (+30)
     • Mood match (+30)
     • Energy similarity (+7.9)
     • Tempo Bpm similarity (+7.9)
     • Valence similarity (+7.8)
     • Acousticness similarity (+7.6)

2. Concrete Pulse — Metro Verse (hip-hop, intense)
   Score: 58.50
     • Mood match (+30)
     • Energy similarity (+7.7)
     • Tempo Bpm similarity (+6.9)
     • Valence similarity (+6.5)
     • Acousticness similarity (+7.4)

3. Gym Hero — Max Pulse (pop, intense)
   Score: 58.46
     • Mood match (+30)
     • Energy similarity (+7.9)
     • Tempo Bpm similarity (+7.1)
     • Valence similarity (+5.4)
     • Acousticness similarity (+8.0)

4. Iron Horizon — Black Signal (metal, aggressive)
   Score: 30.29
     • Energy similarity (+7.7)
     • Tempo Bpm similarity (+7.2)
     • Valence similarity (+7.4)
     • Acousticness similarity (+7.9)

5. Electric Bloom — Prism Current (electronic, energetic)
   Score: 28.02
     • Energy similarity (+7.5)
     • Tempo Bpm similarity (+7.3)
     • Valence similarity (+5.5)
     • Acousticness similarity (+7.7)

============================================================
```

### Adversarial and edge-case profiles

These profiles were designed to try to "trick" the scoring logic:

| Profile | What it probes |
|---|---|
| Conflicting: Melancholic but 0.95 Energy | Labels say slow and sad, numeric targets say loud and fast. Which side wins? |
| Unknown Labels: K-Pop / Sad | Genre and mood that do not exist in the catalog. |
| Split Labels: Pop + Chill | No song is both, so genre and mood (equal weights) compete. |
| Messy Casing: '  LoFi ' / 'CHILL' | Case and whitespace normalization. |
| Out of Range: energy 1.5, tempo 300 | Targets outside valid ranges. Similarity must clamp at 0, never go negative. |
| Empty Profile | No preferences at all. |

#### Conflicting: Melancholic but 0.95 Energy

```text
============================================================
 Conflicting: Melancholic but 0.95 Energy: top 5
 Profile: genre='classical', mood='melancholic', energy=0.95, tempo_bpm=160, acousticness=0.0
============================================================

1. Winter Cathedral — Nocturne Hall (classical, melancholic)
   Score: 65.62
     • Genre match (+30)
     • Mood match (+30)
     • Energy similarity (+2.2)
     • Tempo Bpm similarity (+3.3)
     • Acousticness similarity (+0.2)

2. Quiet Orbit — Glass Meridian (ambient, melancholic)
   Score: 36.28
     • Mood match (+30)
     • Energy similarity (+2.4)
     • Tempo Bpm similarity (+3.4)
     • Acousticness similarity (+0.5)

3. Iron Horizon — Black Signal (metal, aggressive)
   Score: 23.35
     • Energy similarity (+7.9)
     • Tempo Bpm similarity (+7.8)
     • Acousticness similarity (+7.7)

4. Storm Runner — Voltline (rock, intense)
   Score: 22.48
     • Energy similarity (+7.7)
     • Tempo Bpm similarity (+7.6)
     • Acousticness similarity (+7.2)

5. Gym Hero — Max Pulse (pop, intense)
   Score: 22.04
     • Energy similarity (+7.8)
     • Tempo Bpm similarity (+6.6)
     • Acousticness similarity (+7.6)

============================================================
```

#### Unknown Labels: K-Pop / Sad

```text
============================================================
 Unknown Labels: K-Pop / Sad: top 5
 Profile: genre='k-pop', mood='sad', energy=0.9
============================================================

1. Storm Runner — Voltline (rock, intense)
   Score: 7.92
     • Energy similarity (+7.9)

2. Concrete Pulse — Metro Verse (hip-hop, intense)
   Score: 7.84
     • Energy similarity (+7.8)

3. Gym Hero — Max Pulse (pop, intense)
   Score: 7.76
     • Energy similarity (+7.8)

4. Electric Bloom — Prism Current (electronic, energetic)
   Score: 7.68
     • Energy similarity (+7.7)

5. Iron Horizon — Black Signal (metal, aggressive)
   Score: 7.52
     • Energy similarity (+7.5)

============================================================
```

#### Split Labels: Pop + Chill

```text
============================================================
 Split Labels: Pop + Chill: top 5
 Profile: genre='pop', mood='chill', energy=0.5
============================================================

1. Midnight Coding — LoRoom (lofi, chill)
   Score: 37.36
     • Mood match (+30)
     • Energy similarity (+7.4)

2. Library Rain — Paper Lanterns (lofi, chill)
   Score: 36.80
     • Mood match (+30)
     • Energy similarity (+6.8)

3. Spacewalk Thoughts — Orbit Bloom (ambient, chill)
   Score: 36.24
     • Mood match (+30)
     • Energy similarity (+6.2)

4. Sunrise City — Neon Echo (pop, happy)
   Score: 35.44
     • Genre match (+30)
     • Energy similarity (+5.4)

5. Gym Hero — Max Pulse (pop, intense)
   Score: 34.56
     • Genre match (+30)
     • Energy similarity (+4.6)

============================================================
```

#### Messy Casing: '  LoFi ' / 'CHILL'

```text
============================================================
 Messy Casing: '  LoFi ' / 'CHILL': top 5
 Profile: genre='  LoFi ', mood='CHILL'
============================================================

1. Midnight Coding — LoRoom (lofi, chill)
   Score: 60.00
     • Genre match (+30)
     • Mood match (+30)

2. Library Rain — Paper Lanterns (lofi, chill)
   Score: 60.00
     • Genre match (+30)
     • Mood match (+30)

3. Spacewalk Thoughts — Orbit Bloom (ambient, chill)
   Score: 30.00
     • Mood match (+30)

4. Focus Flow — LoRoom (lofi, focused)
   Score: 30.00
     • Genre match (+30)

5. Sunrise City — Neon Echo (pop, happy)
   Score: 0.00
     • No preferences matched

============================================================
```

#### Out of Range: energy 1.5, tempo 300

```text
============================================================
 Out of Range: energy 1.5, tempo 300: top 5
 Profile: energy=1.5, tempo_bpm=300
============================================================

1. Iron Horizon — Black Signal (metal, aggressive)
   Score: 4.93
     • Energy similarity (+3.7)
     • Tempo Bpm similarity (+1.2)

2. Storm Runner — Voltline (rock, intense)
   Score: 3.88
     • Energy similarity (+3.3)
     • Tempo Bpm similarity (+0.6)

3. Gym Hero — Max Pulse (pop, intense)
   Score: 3.44
     • Energy similarity (+3.4)

4. Concrete Pulse — Metro Verse (hip-hop, intense)
   Score: 3.04
     • Energy similarity (+3.0)

5. Electric Bloom — Prism Current (electronic, energetic)
   Score: 2.88
     • Energy similarity (+2.9)

============================================================
```

#### Empty Profile

```text
============================================================
 Empty Profile: top 5
 Profile: (none)
============================================================

1. Sunrise City — Neon Echo (pop, happy)
   Score: 0.00
     • No preferences matched

2. Midnight Coding — LoRoom (lofi, chill)
   Score: 0.00
     • No preferences matched

3. Storm Runner — Voltline (rock, intense)
   Score: 0.00
     • No preferences matched

4. Library Rain — Paper Lanterns (lofi, chill)
   Score: 0.00
     • No preferences matched

5. Gym Hero — Max Pulse (pop, intense)
   Score: 0.00
     • No preferences matched

============================================================
```

</details>

---

## Stretch Features

### 1. Advanced song features

`data/songs.csv` has five new columns, and each is scored only when the listener sets a preference for it:

| Column | Meaning | How it is scored (balanced mode) |
|---|---|---|
| `popularity` | 0–100 | Up to 8 points: `8 × (1 − gap / 100)` |
| `release_decade` | e.g. `1980` | Up to 8 points: `8 × (1 − gap / 50)`, so 5+ decades away earns 0 |
| `mood_tags` | Detailed tags, `|`-separated (e.g. `nostalgic|cinematic`) | Up to 10 points, split across the listener's tags: 2 tags wanted, 1 matched = +5 |
| `instrumentalness` | 0–1, how vocal-free the track is | Up to 8 points, like energy |
| `speechiness` | 0–1, how much spoken word / rap | Up to 8 points, like energy |

Because the new features add points, a listener who sets all of them can now score above 100 (the maximum is 142). Three new profiles in `src/main.py` use these features: *Nostalgic 80s Night Drive*, *Hidden-Gem Study Session*, and *Modern Hype Workout*.

### 2. Scoring modes (Strategy pattern)

Each mode is a `ScoringStrategy` object in `src/recommender.py`. All modes share one `score()` method and differ only in their weights. Pick a mode with `--mode`:

| Mode | Genre | Mood | Mood tags | Numeric features |
|---|---|---|---|---|
| `balanced` (default) | 30 | 30 | 10 | 8 each |
| `genre-first` | 50 | 15 | 5 | 5 each |
| `mood-first` | 10 | 45 | 25 | 4 each (valence 8) |
| `energy-focused` | 10 | 10 | 5 | energy 40, tempo 20, danceability 8, others 3 |

Mode really does change the results. The clearest case is the *Conflicting: Melancholic but 0.95 Energy* profile, which `balanced` gets wrong:

| Mode | #1 | #2 | #3 |
|---|---|---|---|
| balanced | Winter Cathedral (65.6) | Quiet Orbit (36.3) | Iron Horizon (23.4) |
| genre-first | Winter Cathedral (68.5) | Quiet Orbit (18.9) | Iron Horizon (14.6) |
| mood-first | Winter Cathedral (57.8) | Quiet Orbit (48.1) | Iron Horizon (11.7) |
| **energy-focused** | **Iron Horizon (61.9)** | Storm Runner (60.1) | Gym Hero (58.6) |

For *Split Labels: Pop + Chill*, `genre-first` puts the pop songs (*Sunrise City*, *Gym Hero*) first, while `mood-first` puts the chill songs first.

### 3. Diversity penalty

With `--diverse`, the top list is built one song at a time. Before each pick, every remaining song loses **15 points for each song by the same artist** and **8 points for each song in the same genre** already in the list. Each penalty is shown as a reason. With the defaults, diversity is off, so the main results above are unchanged.

| Chill Lofi, balanced | #1 | #2 | #3 | #4 | #5 |
|---|---|---|---|---|---|
| Without `--diverse` | Library Rain | Midnight Coding | Focus Flow | Spacewalk Thoughts | Coffee Shop Stories |
| With `--diverse` | Library Rain | Midnight Coding (−8) | Spacewalk Thoughts | Coffee Shop Stories | Focus Flow (−15 artist, −16 genre) |

*Focus Flow* drops from #3 to #5 because it is the third lofi song and the second song by *LoRoom*.

### 4. Summary table

Results print as a [`tabulate`](https://pypi.org/project/tabulate/) grid, with every score reason on its own line:

```text
==============================================================================
 Nostalgic 80s Night Drive: top 3
 Profile:   genre='synthwave', mood='moody', energy=0.7, release_decade=1980, mood_tags=nostalgic|cinematic, popularity=55, instrumentalness=0.6
 Mode:      balanced: Genre and mood weigh the same; every numeric feature is worth up to 8.
 Diversity: off
==============================================================================
╭─────┬─────────────────────┬────────────────┬─────────┬────────────────────────────────────────╮
│   # │ Song / Artist       │ Genre / Mood   │   Score │ Why (score breakdown)                  │
├─────┼─────────────────────┼────────────────┼─────────┼────────────────────────────────────────┤
│   1 │ Night Drive Loop    │ synthwave      │  100.96 │ Genre match (+30)                      │
│     │ Neon Echo           │ moody          │         │ Mood match (+30)                       │
│     │                     │                │         │ Mood tags nostalgic, cinematic (+10.0) │
│     │                     │                │         │ Energy similarity (+7.6)               │
│     │                     │                │         │ Popularity similarity (+7.8)           │
│     │                     │                │         │ Release decade similarity (+8.0)       │
│     │                     │                │         │ Instrumentalness similarity (+7.6)     │
├─────┼─────────────────────┼────────────────┼─────────┼────────────────────────────────────────┤
│   2 │ Golden Highway      │ country        │   30.68 │ Mood tags nostalgic (+5.0)             │
│     │ Redline County      │ hopeful        │         │ Energy similarity (+7.8)               │
│     │                     │                │         │ Popularity similarity (+8.0)           │
│     │                     │                │         │ Release decade similarity (+6.4)       │
│     │                     │                │         │ Instrumentalness similarity (+3.4)     │
├─────┼─────────────────────┼────────────────┼─────────┼────────────────────────────────────────┤
│   3 │ Coffee Shop Stories │ jazz           │   29.24 │ Mood tags nostalgic (+5.0)             │
│     │ Slow Stereo         │ relaxed        │         │ Energy similarity (+5.4)               │
│     │                     │                │         │ Popularity similarity (+6.9)           │
│     │                     │                │         │ Release decade similarity (+4.8)       │
│     │                     │                │         │ Instrumentalness similarity (+7.2)     │
╰─────┴─────────────────────┴────────────────┴─────────┴────────────────────────────────────────╯
```

---

## Agentic Loop, Grounded Explanations, and Reliability

Three more layers sit on top of the recommender. Everything runs locally and gives the same results every time: no LLM or API key is needed.

| Feature | Files | What it adds |
|---|---|---|
| Agentic planning + error logging | [`src/agent.py`](src/agent.py) | A plan → act → observe → critique → revise loop, with a step-by-step trace and a log file |
| Bias detection, metrics, RAG + validation | [`src/explain.py`](src/explain.py), [`src/metrics.py`](src/metrics.py), [`data/knowledge_base.json`](data/knowledge_base.json) | Cited explanations from a knowledge base, a check of every claim, bias flags, evaluation metrics |
| Reliability scoring + self-critique | [`src/reliability.py`](src/reliability.py) | A 0–1 confidence score per list and per song, and a rule for when a revision may be kept |

```bash
python -m src.main --agent --profile conflicting   # watch the agent plan, critique and revise
python -m src.main --agent                         # every profile
python -m src.main --evaluate                      # baseline vs agent, with metrics, for every profile
python -m src.main --agent -v                      # also stream the log to the terminal
python -m src.main --agent --max-iterations 1      # no revisions: plan, rank and critique only
```

Every run writes a full DEBUG log to `logs/recommender.log`, which git ignores.

### How the loop works

```text
preferences ─► PLAN: validate input, list the steps, note the risks it can already see
                │    (e.g. "genre 'k-pop' is not in the catalog")
                ▼
        ┌──► ACT: rank_songs(mode, diversity)
        │       ▼
        │   OBSERVE: retrieve passages + explain each song (RAG) → validate every claim
        │            → detect bias → score reliability
        │       ▼
        │   CRITIQUE: turn bias flags into fixes ("switch_mode:energy-focused", "enable_diversity")
        │       ▼
        └── REVISE: try the first untried fix; keep it only if reliability goes up,
                    or if it resolves its flag at a cost of at most 0.02 (otherwise revert)
                ▼
             STOP: when no untried fixes are left or the iteration budget (3) is used
```

**Error logging.** Bad input is logged and dropped instead of crashing the run. That covers non-numeric or NaN targets (e.g. `energy='loud'`), unknown keys, and an unknown mode, which falls back to balanced. If an attempt fails partway, the full traceback goes to the log and the agent keeps the last good list. Explanations that fail validation are logged at ERROR level.

### Grounded explanations (RAG) and validation

1. **Retrieve.** `data/knowledge_base.json` has 27 short passages: 14 genres, 5 mood families, 3 feature notes, and 5 bias notes. For each song, the agent retrieves the passage for **that song's own genre**, plus the best-matching mood or feature passage. Retrieval scores exact topic matches first, then shared words (TF-IDF).
2. **Generate.** The explanation combines the song's actual score breakdown with the retrieved passages, and cites each passage, e.g. `[genre-lofi]`.
3. **Validate.** Each explanation is checked again before it is shown:
   - every "+points" claim must appear in the scoring breakdown;
   - the claimed points must add up to the score, within rounding;
   - every citation must exist and must have been retrieved for this song;
   - a genre passage may only be cited for a song of that genre.

   Explanations that fail are marked INVALID and lower reliability.

This is retrieval-augmented *templating*, not text generation by a language model. Because no model writes free text, every sentence can be traced to either the score or a cited passage.

### Bias flags

| Flag | Severity | Triggered when | Fix the agent tries |
|---|---|---|---|
| `label_over_sound` | warning | A top-3 song gets ≥ 60% of its score from labels, fits the requested sound < 50%, and another song fits it ≥ 80% | `switch_mode:energy-focused` |
| `unknown_label` | warning | The listener's genre or mood is not in the catalog | none: confidence stays low |
| `no_preferences` | warning | Nothing can be scored | none |
| `artist_repetition` | info | An artist appears twice | `enable_diversity` |
| `genre_concentration` | info | More than 60% of the list is one genre | `enable_diversity` |
| `popularity_skew` | info | The list averages 10+ popularity points above the catalog, though the listener didn't ask for popularity | none |
| `weak_matches` | info | Songs earn under 25% of the possible score (filler) | none |

Each flag cites a bias passage from the knowledge base. When there is no fix, the agent reports low confidence instead of hiding the problem.

### Reliability score

`reliability = 0.5 × top fit + 0.3 × mean fit + 0.2 × share of valid explanations − 0.15 per warning − 0.05 per info flag`, clamped to the range 0–1.

**Fit** is a song's score divided by the best score possible for that listener and mode. It is also shown per song in the **Fit** column. Labels: high ≥ 0.75, medium ≥ 0.5, otherwise low.

### Results (`python -m src.main --evaluate`)

| Profile | Baseline | Agent | What the agent did |
|---|---|---|---|
| Conflicting: Melancholic but 0.95 Energy | 0.56 medium | **0.73 medium** | Flagged `label_over_sound` and switched to energy-focused. #1 is now *Iron Horizon*, not the quiet *Winter Cathedral* |
| Hidden-Gem Study Session | 0.77 high | **0.81 high** | Enabled diversity: the second *LoRoom* song was swapped out and `artist_repetition` was resolved |
| Messy Casing | 0.78 high | **0.80 high** | Enabled diversity, which resolved `artist_repetition` |
| Chill Lofi | 0.85 high | 0.85 high | Tried diversity, but *LoRoom* was still listed twice, so the revision was **rejected** and reverted |
| Unknown Labels: K-Pop / Sad | 0.00 low | 0.00 low | No fix exists, so it kept low confidence and warned about both unknown labels |
| Empty Profile | 0.05 low | 0.05 low | Flagged `no_preferences` |
| The other 6 profiles | 0.32–0.84 | unchanged | No fixable flags |

Averaged over all 12 profiles: mean fit 0.44 → 0.46, genre variety 0.78 → 0.83, artist variety 0.95 → 0.98, and 60 of 60 explanations passed validation.

**Trade-offs the evaluation exposed:**

- Label hit rate fell from 0.52 to 0.45. The Conflicting listener now gets songs that sound right but don't carry the labels they typed.
- Exposure got *less* even: the Gini went from 0.37 to 0.40. The fix moved one more list into the loud cluster, and *Gym Hero* is still in 67% of lists.
- *Velvet Evening* is never recommended to any profile.

Fixing one listener's problem can shift the fairness of the whole system in the opposite direction.

**Limits.** Reliability is measured by the system's own rules, not by real listeners, so "high confidence" means "close to what was asked for", not "the user will like it". The thresholds and penalties are hand-picked; they are named constants at the top of `explain.py` and `reliability.py`.

---

## Evaluation: Accuracy and Surprises

**Do the results feel right?** For the three standard profiles, yes. Each #1 pick is the song I would have chosen by hand: *Sunrise City* for High-Energy Pop, *Library Rain* / *Midnight Coding* for Chill Lofi, and *Storm Runner* for Deep Intense Rock. The lower slots also make sense (e.g. *Spacewalk Thoughts*, a chill ambient song, appears for the lofi listener).

**Why did *Sunrise City* rank first for High-Energy Pop?** It is the only song in the catalog that is both `pop` **and** `happy`, so it is the only song that collects both label bonuses (+30 genre, +30 mood = 60). Its numeric features are also close to every target (energy 0.82 vs 0.85, tempo 118 vs 125, etc.), adding 37.97 of a possible 40, for 97.97 total. No other song can reach 60 label points, so even a perfect numeric match (max 40 from numerics + 30 from one label = 70) cannot catch it.

**Surprises:**

- **Labels beat numbers, even when the numbers disagree strongly.** In *Conflicting: Melancholic but 0.95 Energy*, *Winter Cathedral* (energy 0.22, 66 BPM) wins with only 5.7 numeric points, because 60 label points outweigh the maximum 40 numeric points. Loud songs that match the requested energy and tempo (*Iron Horizon*, *Storm Runner*) are stuck below 24. With genre + mood worth 60 and numerics capped at 40, a full label match can never be beaten by numeric similarity alone.
- **Exact genre matching is brittle.** *Rooftop Lights* is `indie pop` + `happy`, a natural fit for a happy pop listener, but `indie pop` ≠ `pop`, so it gets no genre points and ranks below *Gym Hero* (`pop` + `intense`).
- **One song shows up everywhere.** *Gym Hero* appears in the top 5 for 7 of the 9 profiles. The catalog has only 18 songs and a cluster of high-energy tracks (*Gym Hero*, *Storm Runner*, *Concrete Pulse*, *Electric Bloom*, *Iron Horizon*), so any profile asking for high energy, or with labels that match nothing, falls back to that same cluster. This is a dataset-size problem more than a weight problem.
- **Unmatched labels are silently ignored.** For *K-Pop / Sad*, the system recommends rock, hip-hop, and metal purely on energy, and the scores (~7.9 / 100) are the only hint that nothing actually matched.
- **Ties fall back to CSV order.** In *Messy Casing* and *Empty Profile*, songs with identical scores keep catalog order (Python's sort is stable), so *Sunrise City* fills slot 5 with a score of 0 and appears #1 for a user with no preferences. The system never says "I have nothing good for you."
- **Edge cases that worked correctly:** case/whitespace normalization (`'  LoFi '` matched `lofi`), and out-of-range targets clamp to 0 points rather than producing negative scores.

---

## Experiments You Tried

### Weight Shift: double energy, halve genre

**Change (temporary, in `src/recommender.py`):** `GENRE_WEIGHT` 30 → 15, and energy similarity multiplied by 2 (max 8 → 16 points). Mood and the other numeric features were unchanged.

**Math check:** maximum possible score becomes 15 + 30 + 16 + 4 × 8 = **93** (was 100). Verified in code: a song scored against its own exact values gets 93.0; an energy-only profile maxes out at 16.0; out-of-range targets still clamp to 0; all catalog scores stayed within [0, 93]. Two unit tests failed during the experiment, as expected, because they assert the baseline weights (equal genre and mood weights; a specific ranking). The code was then reverted and all tests pass again.

**Rankings, baseline vs. experiment (top 5):**

| Profile | Rank | Baseline | Score | Experiment | Score |
|---|---|---|---|---|---|
| High-Energy Pop | 1 | Sunrise City | 97.97 | Sunrise City | 90.73 |
| | 2 | Gym Hero | 68.13 | **Rooftop Lights** | 74.19 |
| | 3 | Rooftop Lights | 66.91 | Gym Hero | 60.49 |
| Chill Lofi | 1 | Library Rain | 83.13 | Library Rain | 75.89 |
| | 2 | Midnight Coding | 82.81 | Midnight Coding | 75.49 |
| | 3 | Focus Flow | 53.43 | **Spacewalk Thoughts** | 58.69 |
| | 4 | Spacewalk Thoughts | 51.49 | Focus Flow | 46.27 |
| Deep Intense Rock | 1 | Storm Runner | 91.18 | Storm Runner | 84.10 |
| | 2 | Concrete Pulse | 58.50 | **Gym Hero** | 66.38 |
| | 3 | Gym Hero | 58.46 | Concrete Pulse | 66.18 |
| Split Labels: Pop + Chill | 1–3 | chill songs | 36–37 | chill songs | 42–45 |
| | 4 | Sunrise City (pop) | 35.44 | Sunrise City (pop) | 25.88 |
| Conflicting: Melancholic, 0.95 Energy | 1 | Winter Cathedral | 65.62 | Winter Cathedral | 52.78 |

**What I learned:**

- The **#1 song did not change for any profile.** The strongest matches are robust to this weight change.
- **Mood now dominates genre** (30 vs 15), so songs that share the listener's *mood* move up: *Rooftop Lights* (happy) passes *Gym Hero* (intense) for the pop listener, which feels *more* correct, and *Spacewalk Thoughts* (chill) passes *Focus Flow* (lofi, focused) for the lofi listener.
- In *Split Labels*, the gap between mood-matching and genre-matching songs widened from ~1–2 points to ~17, so the system now clearly prefers "right vibe, wrong genre" over "right genre, wrong vibe."
- Even with energy doubled, the *Conflicting* profile still recommends the low-energy *Winter Cathedral* first (52.78 vs 31.27 for *Iron Horizon*). Labels (45 points) still outweigh the numerics this profile can earn (energy + tempo + acousticness = max 32). Fixing that would need a bigger change than a weight shift.
- The experiment showed the system is **sensitive in the middle of the list but stable at the top**. Ranks 2–4 reorder easily because many songs sit within a few points of each other.

**More accurate, or just different?** Mostly just different, with two small accuracy gains. The gains: *Rooftop Lights* (happy) beating *Gym Hero* (intense) for a happy pop fan, and *Spacewalk Thoughts* (chill) beating *Focus Flow* (focused) for a chill lofi fan, both match my intuition better. Everything else is a reshuffle rather than an improvement: the #1 song never changed; the *Deep Intense Rock* swap of *Gym Hero* and *Concrete Pulse* is decided by 0.2 points; the *Unknown Labels* and *Out of Range* profiles return the same songs with scores doubled; and the *Conflicting* profile is still wrong. I reverted to the original weights because the gains were small and the real problem (labels overpowering numbers) needs a structural fix, not a weight tweak.

---

## Limitations and Risks

The catalog contains only 18 hand-labeled songs, with many genres represented by one track. Genre and mood matches are exact, the CLI profiles are predefined, and the system has no lyrics, listening history, or feedback from real listeners. Reliability measures agreement with the recommender's own rules, not whether a person will enjoy a song. The [model card](model_card.md) describes the intended use, limitations, and responsible-AI reflection in more detail.

## Reflection

Building this system showed me how much a recommendation depends on the data and scoring rules chosen by its designer. Testing edge cases and comparing results helped separate “the code runs” from “the output is useful”; in particular, a mathematically valid label match can still miss a listener's intent. The system is a small, explainable experiment, not evidence that these rankings generalize to real listeners.



