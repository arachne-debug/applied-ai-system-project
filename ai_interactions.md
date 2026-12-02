# AI Interactions Log

> **Stretch features only.** Only fill in the sections that apply to stretch features you attempted. If you did not attempt a stretch feature, leave its section blank or delete it. This file is not required for the core project.

---

## Agentic Workflow (SF8)

> Document your experience using an AI agent (e.g., Cursor Agent, Claude, Copilot) to make multi-step changes autonomously.

**What task did you give the agent?**

I asked Claude Code, working in agent mode inside VS Code, to complete all four stretch challenges in one multi-step task:

1. Add 5+ advanced song attributes to `data/songs.csv` and score them in `src/recommender.py`.
2. Add switchable scoring modes using a modular design pattern.
3. Add a diversity penalty for repeated artists and genres.
4. Print the results as a formatted table that includes the reasons for each score.

**Prompts used:**

The main prompt was the challenge list itself. For Challenge 1, it said:

> Introduce 5 or more complex attributes to your dataset that are not currently present in the baseline data, such as Song Popularity (0-100), Release Decade, or Detailed Mood Tags (e.g., "nostalgic," "aggressive," "euphoric"). Update both data/songs.csv and the scoring logic in src/recommender.py so scoring accounts for the new attributes.

The prompts for the diversity rule and the table are in their own sections below.

**What did the agent generate or change?**

- **`data/songs.csv`:** added five columns for all 18 songs: `popularity` (0–100), `release_decade`, `mood_tags` (`|`-separated, e.g. `nostalgic|brooding|cinematic`), `instrumentalness` (0–1), and `speechiness` (0–1).
- **`src/recommender.py`:**
  - The new numeric features are scored by closeness, like energy. Decade uses a 50-year range.
  - Mood tags give partial credit for each tag that matches.
  - `load_songs` parses the new columns.
  - `Song` and `UserProfile` have new optional fields.
  - A song with a missing value is skipped instead of crashing.
  - It also added the scoring modes, the diversity re-ranking, and a new `rank_songs()` that returns the reasons as a list.
- **`src/main.py`:** argparse flags (`--mode`, `--diverse`, `--profile`, `-k`, `--list-modes`), three new profiles that use the advanced features, and a `tabulate` table.
- **`tests/test_recommender.py`:** 12 new tests (17 total), covering every challenge.
- **`requirements.txt`:** added `tabulate`.
- **`README.md`:** added run options and a "Stretch Features" section.

**What did you verify or fix manually?**

- **Old results still hold.** I ran the original code (from git `HEAD`) and the new code on the nine original profiles. In `balanced` mode without diversity, the top 5 and the scores matched exactly, so the existing model card and README numbers are still valid.
- **One test was wrong.** In its first diversity test, the agent expected a penalized pop song to drop below a rock song. The math said otherwise: 60 − 15 − 8 = 37 still beats 30. The code was correct and the test's expectation was wrong, so the test was changed to a mood-only profile where the penalty actually decides the order. A good reminder to check the arithmetic, not just whether the test passes.
- **Hand-checked numbers.** Two decades away = 8 × (1 − 20/50) = 4.8 points. Matching one of two wanted mood tags = +5. The maximum score with every preference set = 30 + 30 + 10 + 9 × 8 = 142.
- **Ran every profile in every mode** and read the output to make sure each mode changes the rankings in the way its name says.
- *(Add your own checks here, e.g. whether the new tag and decade values feel right for each song.)*

---

## Design Pattern (SF10)

> Document how AI helped you choose or implement a design pattern.

**Which design pattern did you use?**

The **Strategy pattern**. Each scoring mode (`balanced`, `genre-first`, `mood-first`, `energy-focused`) is an interchangeable `ScoringStrategy` object. The ranking code takes whichever strategy it is given and calls `strategy.score(preferences, song)`, without knowing which mode it is.

**How did AI help you brainstorm or implement it?**

With `recommender.py` attached, the AI and I compared three designs:

1. **`if mode == ...` branches inside the scoring function.** This is the quickest, but every new mode means editing the scoring logic, and the branches get tangled. Rejected.
2. **One subclass per mode, each overriding `score()`.** This is the classic Strategy pattern, but the four modes would copy almost the same code, since they only differ in how much each signal is worth. Too much repeated code.
3. **A single strategy class configured by its weights.** Each mode is an instance with its own weights: genre, mood, mood tags, and numeric features (with per-feature overrides). There is one scoring algorithm, and adding a mode is one new entry. **Chosen.**

The AI also suggested:

- Keeping a `SCORING_MODES` registry, so the CLI's `--mode` choices come straight from it.
- Letting functions accept either a mode name or a strategy object (`get_scoring_mode`), so tests or experiments can pass in a custom strategy.
- Making `balanced` reproduce the original weights exactly, so earlier results stay comparable.

**How does the pattern appear in your final code?**

- `ScoringStrategy` (a frozen dataclass with a `score()` method) in [`src/recommender.py`](src/recommender.py).
- The four strategy instances `BALANCED`, `GENRE_FIRST`, `MOOD_FIRST`, `ENERGY_FOCUSED`, and the `SCORING_MODES` registry.
- `get_scoring_mode()` turns a mode name into a strategy. `rank_songs()`, `recommend_songs()`, `score_song()`, and `Recommender(mode=...)` all hand off to the chosen strategy.
- [`src/main.py`](src/main.py) builds `--mode` choices from `SCORING_MODES`.

---

## Diversity and Fairness Logic

**Prompt used for the diversity rule:**

> Add an optional diversity re-ranking step to `rank_songs` in `src/recommender.py`. Build the top-k list one song at a time. Before each pick, re-score every remaining song: if its artist is already in the list, subtract 15 points for each song by that artist already picked, and subtract 8 points for each song from the same genre already picked. Compare artist and genre ignoring case and extra spaces. Add each penalty to the song's reasons (e.g. "Diversity: artist already listed (-15)") so the user can see why it moved down. Keep it off by default so the existing results don't change, and keep ties in their original order.

**Result:** `rank_songs(..., diversity=True)` and `python -m src.main --diverse`. Example: for *Chill Lofi*, *Focus Flow* (third lofi song, second *LoRoom* song) drops from #3 to #5 with −31 points, and *Spacewalk Thoughts* and *Coffee Shop Stories* move up. The penalties are tunable through `artist_penalty` and `genre_penalty`.

**Note:** with the defaults, genre + mood labels (60 points) still outweigh a single genre penalty, so a strong second lofi song still ranks #2. The penalty reduces repetition without throwing away clearly good matches.

---

## Visual Summary Table

**Prompt used:**

> Suggest a way to show the top recommendations in the terminal as a readable table using the `tabulate` library (or plain ASCII if that's simpler). The table must include the "reasons" for each score, each reason on its own line inside the cell, along with the rank, title, artist, genre, mood, and the final score. Put the profile, scoring mode, and whether diversity is on above the table.

**Result:** `recommendation_table()` in [`src/main.py`](src/main.py) uses `tabulate(..., tablefmt="rounded_grid")`. Multi-line cells show the title above the artist, the genre above the mood, and one reason per line. The header shows the profile, the mode's description, and the diversity settings. `--list-modes` prints the modes as a table too. A test checks that every reason appears in the rendered table.

---

## Agentic Loop, RAG Validation, and Reliability Scoring

**Prompt used:**

> Integrate agentic planning and error-logging into the existing workflow (Agentic loop + logging). Extend explanation module with bias detection and evaluation metrics (RAG + validation). Add reliability scoring or self-critique loop (Testing + confidence scoring).

**Design decisions made with the AI:**

- **No LLM.** The project has no API key or model dependency, so the agent, the retrieval step, and the critique all run locally and give the same result every time. "RAG" here means retrieving passages from `data/knowledge_base.json` and building explanations around them with citations. It does not mean a model writing free text. That trade-off makes every claim checkable.
- **The agent's tools are the features that already existed.** Its only actions are switching the scoring mode and enabling the diversity penalty, so its revisions are easy to explain.
- **The scorer was refactored to return a structured breakdown** (`ScoringStrategy.breakdown()`), so that the validator, bias detector, and confidence scores all read from one source. In balanced mode the rankings and scores stayed identical, which I checked against the original code.

**What the AI generated:**

- `src/agent.py`: the plan → act → observe → critique → revise loop, input checking that logs and drops bad values, `configure_logging()`, and a step-by-step trace.
- `src/explain.py`: retrieval, cited explanations, the explanation validator, and 7 bias flags.
- `src/metrics.py`: fit, label hit rate, variety, novelty, catalog coverage, and exposure Gini.
- `src/reliability.py`: the reliability score, confidence labels, and the critique and accept/reject rules.
- `src/main.py`: the `--agent`, `--evaluate`, `--max-iterations`, and `-v` flags, plus a **Fit** column in the table.
- `tests/test_agent.py`: 29 tests (46 in total).

**Problems found while verifying, and how they were fixed:**

1. **An explanation cited the wrong genre.** *Gym Hero* (pop) was explained with the hip-hop passage, because both share the "speechiness" topic, and the validator passed it. The fix: retrieval now uses only the passage for the song's own genre, and the validator rejects a genre passage cited for a different genre. A test covers this case.
2. **The agent kept a revision that did nothing.** For *Chill Lofi*, diversity only reordered the list: *LoRoom* was still in it twice, and reliability was unchanged. The agent kept the revision anyway. The accept rule now requires that reliability goes up, or that the revision resolves the flag it targeted. Such revisions are now rejected and reverted, and a test covers this.
3. **A flag that was just noise.** `popularity_skew` fired on the Empty Profile, whose list is only catalog order. It is now skipped when nothing can be scored.
4. **A wrong test.** One test asserted the wrong behavior for critique ordering. The code was right, so the test was rewritten to check the real property.
5. **Display bugs.** tabulate turned "60.10" into "60.1", and line wrapping split citations like `[genre-pop]` at the hyphen. Both are fixed.

**Manual verification notes:**

- Ran `--agent` on every profile and read each trace to make sure every revision made sense. Ran `--evaluate` to compare the baseline with the agent.
- Checked every explanation in every attempt for every profile: all of them pass validation and cite 2 relevant passages.
- Confirmed that the validator catches tampering: an inflated "+50" claim, a made-up citation, and a wrong-genre citation are all caught (see the tests).
- Reported the trade-offs honestly instead of only the gains: exposure Gini got worse (0.37 → 0.40) and label hit rate dropped (0.52 → 0.45).
- **Reproducible agent trace:** ran `python -m src.main --agent --profile conflicting`. The profile requested classical/melancholic labels with energy 0.95 and tempo 160. The agent flagged `label_over_sound`, switched to `energy-focused`, accepted the revision, and raised reliability from 0.56 to 0.73. The final top pick was *Iron Horizon* and all five explanations passed validation.

### Saved Runtime Trace (SF8)

This is the agent's observable action trace from the command above, not hidden model reasoning. Re-run the command from the project root to reproduce it.

```text
act: iteration 1: ranking with balanced
observe: balanced: reliability 0.56 (medium); 5/5 explanations valid; flags: label_over_sound
revise: trying switch_mode:energy-focused because #1 Winter Cathedral fits the requested sound at 23%, while another song fits it at 97%
act: iteration 2: ranking with energy-focused
observe: energy-focused: reliability 0.73 (medium); 5/5 explanations valid; flags: popularity_skew
accept: kept energy-focused: reliability 0.56 -> 0.73, label_over_sound resolved
stop: no untried fixes left
final: energy-focused, reliability 0.73 (medium)
```

**RAG improvement evidence:** shared-topic matching once cited the hip-hop genre passage for *Gym Hero* because both passages mentioned speechiness. Genre retrieval is now constrained to the song's own genre, and validation rejects mismatched genre citations; the current explanation cites `[genre-pop]`. See `test_explanation_cites_the_songs_own_genre` and the validation tests in `tests/test_agent.py`.
