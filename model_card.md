# 🎧 Model Card: Music Recommender Simulation

## 1. Model Name  

**VibeMatch 1.0**

---

## 2. Intended Use  

**Goal / task:** VibeMatch suggests the top 5 songs from a small catalog that best fit one listener's taste. It does not predict ratings or learn from listening history. It just scores each song against the listener's stated preferences and ranks them.

**Assumptions about the user:**

- The user can describe their taste up front with a favorite genre, a favorite mood, and target numbers (like energy).
- Their taste fits one genre and one mood.
- The labels they type match the catalog's labels.

**Intended use:**

- Classroom exploration of how a content-based recommender works.
- Testing how weights and features change rankings.
- Learning to spot bias in a simple, fully explainable system.

**Not intended for:**

- Real users or a real music app. The catalog is only 18 songs.
- Making decisions about artists (who gets promoted, paid, or featured).
- Judging whether someone's taste is "right," or guessing personal traits from their music.
- Any situation where fairness across genres or cultures matters. The data is too small and uneven for that.

---

## 3. How the Model Works  

Every song has a genre, a mood, and five numbers: energy, tempo, valence (how happy it sounds), danceability, and acousticness.

The listener says what they like. For each song, VibeMatch adds up points:

- **Same genre as the listener's favorite:** +30 points.
- **Same mood as the listener's favorite:** +30 points.
- **Each number the listener cares about:** up to +8 points. A song gets all 8 if it's an exact match. It gets fewer points the further away it is, and never less than 0.

If the listener doesn't give a preference, that part is skipped. The best possible score is 100.

Then it sorts all songs from highest to lowest score and shows the top 5. Each pick comes with a list of reasons, like "Genre match (+30)" or "Energy similarity (+7.8)".

**Changes from the starter:** The starter's scoring functions were empty, so the rules were written from scratch. Its example profile only used genre, mood, and energy. I also score tempo, valence, danceability, and acousticness. Genre and mood matching ignore capitalization and extra spaces, and every recommendation comes with a reason list.

---

## 4. Data  

- **Size:** 18 songs. The starter had 10; I added 8.
- **Features per song:** title, artist, genre, mood, energy, tempo (BPM), valence, danceability, acousticness.
- **Advanced features (stretch):** popularity (0–100), release decade, detailed mood tags (e.g. `nostalgic|cinematic`), instrumentalness, and speechiness. They only affect scores when a listener sets a preference for them. The original nine test profiles don't, so the evaluation below is unaffected. These values are also one person's estimates.
- **Genres (14):** lofi (3), pop (2), ambient (2), and one song each of rock, jazz, synthwave, indie pop, country, hip-hop, classical, electronic, r&b, metal, and reggae.
- **Moods (11):** chill and intense (3 each); happy, relaxed, and melancholic (2 each); and one each of moody, focused, hopeful, energetic, romantic, and aggressive.

**Limits:**

- Most genres have just one song, so those fans get one real match and then filler.
- Energy is lumpy. Most songs are either quiet (0.22–0.42) or loud (0.68–0.96). Only two are in the middle.
- No lyrics, language, era, region, popularity, or listening history.
- The genre and mood labels are one person's judgment, and there is only one of each per song.
- No non-Western genres (no k-pop, afrobeats, Latin, etc.).

---

## 5. Strengths  

- **Clear-cut tastes work well.** High-Energy Pop got *Sunrise City*, Chill Lofi got *Library Rain*, and Deep Intense Rock got *Storm Runner*. Those are the songs I'd pick by hand.
- **Opposite listeners get opposite results.** The pop and lofi lists share no songs.
- **Every score is explainable.** The reason list shows exactly where each point came from, so it's easy to debug a weird result.
- **It handles messy input.** `'  LoFi '` still matches `lofi`. Out-of-range targets like energy 1.5 don't crash or give negative scores.
- **The top pick is stable.** Halving genre and doubling energy changed ranks 2–4, but never #1.

---

## 6. Limitations and Bias 

**Main weakness: the energy gap barely matters for middle-energy listeners.** Energy similarity is a straight line from the target (`8 × (1 − |gap|)`), so a listener who wants energy 0.5 can be at most 0.46 away from any song in the catalog, and every song earns between 4.3 and 7.7 energy points: a spread of only 3.4 points. A listener at 0.1 or 0.95 sees a spread of about 6 points, so energy separates songs almost twice as well for extreme listeners as for moderate ones. The catalog makes this worse because it is split into a quiet cluster (0.22–0.42) and a loud cluster (0.68–0.96), with only two songs in between (*Velvet Evening* 0.54, *Island Lantern* 0.59). In my *Split Labels: Pop + Chill* test (energy 0.5), neither of those two mid-energy songs reached the top 5. The genre and mood labels decided everything, so a "medium energy" preference effectively gets ignored.

Other filter-bubble effects I found:

- **Labels lock users in.** A full genre + mood match is worth 60 points, and all numeric features together are worth at most 40, so a user is always shown songs with their exact labels first, even when the sound is completely wrong (e.g. a "melancholic but high-energy" listener gets a quiet 0.22-energy classical piece at #1).
- **Small genres get one song, then filler.** 11 of the 14 genres have only one song. A jazz, metal, or country fan gets exactly one genre match, and the rest of their top 5 comes from whatever else is close numerically.
- **Exact labels exclude near-neighbors.** `indie pop` gets no credit from a `pop` fan, and `relaxed` gets no credit from a `chill` fan.
- **The high-energy cluster is a default.** When labels match nothing, the system falls back to the same loud songs (*Gym Hero* appeared in 7 of 9 test profiles).
- **Acoustic preference is all-or-nothing in the `Recommender` class.** `likes_acoustic` maps to a target of exactly 1.0 or 0.0, so someone who likes "somewhat acoustic" music cannot express that.

### Misuse and Safeguards

The system could be misused to promote selected artists while presenting the ranking as objective, or to infer a person's identity or traits from their music preferences. It has no evidence for those inferences and should not be used for artist payment, access, profiling, or other consequential decisions. The current safeguards are visible score reasons, citations, unknown-label and weak-match warnings, conservative confidence scoring, and a local fixed catalog with no user-history collection. Before any real deployment, I would require clear disclosure of ranking criteria, artist-level exposure monitoring, broader and more representative data, data minimization, and human review; these measures would reduce risk but not prove fairness.

---

## 7. Evaluation  

### Profiles tested

I ran `python -m src.main` with nine profiles (full output is in the README):

- **Standard:** High-Energy Pop, Chill Lofi, Deep Intense Rock.
- **Adversarial / edge case:** Conflicting (melancholic mood but 0.95 energy), Unknown Labels (k-pop / sad), Split Labels (pop + chill), Messy Casing (`'  LoFi '` / `'CHILL'`), Out of Range (energy 1.5, tempo 300), Empty Profile.

For each one I checked whether the #1 song is one I would have picked by hand, whether the "reasons" explain the ranking, and whether anything broke (negative scores, crashes, ignored inputs).

### What Surprised Me About Reliability

The most important surprise was that explanation validation and recommendation quality are different checks. All 60 explanations in the profile evaluation passed validation, yet the agent's intervention made exposure less even (Gini 0.37 to 0.40) and reduced label hit rate (0.52 to 0.45). The conflicting profile's reliability improved from 0.56 to 0.73 after switching modes, but that score measures fit to the system's rules, not user satisfaction. Unknown labels correctly drove reliability to 0.00, while the recommender still returned five weak matches. Passing tests and valid citations do not establish that a recommendation is good for a listener.

- The standard profiles all gave the #1 song I expected, but the **Conflicting** profile showed that labels always overpower numbers: the quiet *Winter Cathedral* beat every loud song.
- *Gym Hero* showed up in 7 of the 9 top-5 lists, mostly because the catalog is small and it sits in the dense high-energy cluster.
- When nothing matches, the system doesn't say so. The Empty Profile returns the first five songs in the CSV with a score of 0.
- In the weight-shift experiment (genre 30 → 15, energy max 8 → 16), the #1 song did not change for any profile. Only ranks 2–4 moved, which showed the top of the list is stable but the middle is sensitive.

### Comparing profile pairs

- **High-Energy Pop vs. Chill Lofi:** No overlap at all. Pop's top 5 are all energy ≥ 0.76 with low acousticness; Lofi's are all energy ≤ 0.42 with high acousticness. This makes sense because the two profiles ask for opposite ends of every numeric feature *and* different labels.
- **High-Energy Pop vs. Deep Intense Rock:** 3 of 5 songs overlap (*Gym Hero*, *Concrete Pulse*, *Electric Bloom*), because both want high energy and low acousticness. The difference is at the top: the labels pick *Sunrise City* (pop/happy) vs. *Storm Runner* (rock/intense). Valence also matters: *Gym Hero* (valence 0.77) earns 7.8 valence points for the pop listener (target 0.8) but only 5.4 for the rock listener (target 0.45). That's valid, since rock fans asked for darker-sounding music.
- **Chill Lofi vs. Deep Intense Rock:** No overlap; they're opposites on energy (0.38 vs 0.92), tempo (75 vs 150 BPM), and acousticness (0.8 vs 0.05). Expected.
- **Deep Intense Rock vs. Conflicting (melancholic, 0.95 energy):** Ranks 3–5 of Conflicting (*Iron Horizon*, *Storm Runner*, *Gym Hero*) are the same loud songs Rock likes, because their *numeric* targets are nearly the same. But the melancholic/classical labels push two quiet songs to #1 and #2. This shows the 60-point label bonus beats a near-perfect numeric match. It's valid by the rules, but it doesn't match what that listener would actually want.
- **Unknown Labels (k-pop/sad, energy 0.9) vs. Out of Range (energy 1.5, tempo 300):** Exactly the same five songs, in a slightly different order. Neither profile matches any labels, so both collapse to "loudest songs." Out of Range puts *Iron Horizon* first because it has the highest energy (0.96) and tempo (165). This makes sense, and confirms out-of-range targets clamp to 0 instead of producing negative scores.
- **Chill Lofi vs. Split Labels (pop + chill):** Split's top 3 are the same chill songs Lofi likes (*Midnight Coding*, *Library Rain*, *Spacewalk Thoughts*). Genre and mood are both worth 30, so mood won only because those chill songs are closer to the 0.5 energy target than the pop songs are. The margin was under 2 points, which shows how fragile a tie between equal weights is.
- **High-Energy Pop vs. Split Labels (pop + chill):** Changing only the mood from happy to chill drops *Sunrise City* from #1 (97.97) to #4 (35.44). This confirms mood is weighted exactly as heavily as genre.
- **Chill Lofi vs. Messy Casing (`'  LoFi '` / `'CHILL'`):** Same top 2 (*Library Rain*, *Midnight Coding*), proving case and whitespace are normalized correctly. Without numeric targets those two tie at 60.00, and the order falls back to CSV order, so *Midnight Coding* comes first instead of *Library Rain*.
- **Messy Casing vs. Empty Profile:** Both end with songs scoring 0.00 that are just the next songs in the CSV (*Sunrise City* fills slot 5 in Messy Casing and slot 1 in Empty). This shows the system always returns *k* songs even when it has nothing relevant, which a real app should flag.

### Agent evaluation (`python -m src.main --evaluate`)

An agent layer now critiques each list for bias and revises it. Its only tools are the scoring modes and the diversity penalty. It keeps a revision only if the list becomes more reliable, or if the revision fixes the flagged problem at almost no cost.

- **Fixed:** the *Conflicting* profile. The agent flagged that labels were overriding sound, switched to energy-focused mode, and reliability rose from 0.56 to 0.73.
- **Partly fixed:** artist repetition, in two profiles.
- **Honestly left alone:** profiles that can't be fixed (unknown labels, an empty profile). These keep low confidence and get a warning instead of a fake fix.
- **New finding:** the fix for one listener made exposure across all listeners *less* even. The Gini went from 0.37 to 0.40, and *Gym Hero* still appears in 67% of lists. Label hit rate fell from 0.52 to 0.45.
- **Limit:** reliability is the system grading itself against its own rules, not feedback from real listeners.

---

## 8. Future Work  

**Ideas for improvement:**

1. **Partial credit for similar labels.** Let `indie pop` earn some points from a `pop` fan, and let `relaxed` earn some points from a `chill` fan. That fixes the "close but different label gets zero" problem.
2. **Balance labels and numbers.** Right now a label match (60) always beats the best possible sound match (40). I'd lower the label weights or cap them, so a "sad but high-energy" listener actually gets high-energy songs.
3. **Add variety and an honest "no match."** Limit the top 5 to one song per artist or genre, so the same loud songs don't show up everywhere. Also warn the user when nothing scores well, instead of filling the list with 0-point songs.

---

## 9. Personal Reflection  

**Biggest learning moment.** My biggest learning moment came from the *Conflicting* profile. I asked for melancholic music at 0.95 energy and got a quiet classical piece at #1. Nothing was broken. The code did exactly what I wrote: a genre + mood match is worth 60 points, and the numbers can only add up to 40. That's when I saw that picking the weights *is* designing the recommender. Each number I chose quietly decides whose taste counts. The same thing showed up with energy. A straight-line similarity sounded fair, but it barely separates songs for a middle-energy listener. I would never have spotted that just by reading the formula.

**How AI tools helped, and when I double-checked.** AI was most useful for getting started fast. It drafted the scoring functions, suggested edge-case profiles like messy casing, out-of-range values, and an empty profile, and helped me write clear "reasons" for each recommendation. I didn't take its claims about *results* on trust, though. Any number that went into this card, like *Gym Hero* appearing in 7 of 9 lists, the score spreads, or the #1 song staying the same in the weight-shift experiment, I checked by re-running `python -m src.main` and reading the actual output. I also checked the code against my edge cases myself. For example, I made sure a target of 1.5 clamps to 0 points instead of going negative, and that `'  LoFi '` really matches `lofi`. AI explanations sound confident even when they're guesses, so the program's output was the final word.

**What surprised me about simple algorithms.** I was surprised how "smart" a few lines of addition can feel. When *Sunrise City* came back for the pop listener and *Library Rain* for the lofi listener, with a list of reasons next to each one, it felt like the system understood them. But it doesn't know anything about music. It's just matching labels and measuring distance between numbers. The reasons are a big part of why it feels personal. Seeing "Genre match (+30)" makes a pick feel justified even when the pick is weak. That made me realize real apps can feel trustworthy for the same reason, while hiding the same biases.

**What I'd try next.** I'd add partial credit for similar labels (`indie pop` ≈ `pop`, `relaxed` ≈ `chill`) and rebalance the weights so the sound of a song can beat its labels. I'd add a diversity rule so the same loud songs don't show up in every list, and an honest "no good matches" message instead of filling the top 5 with 0-point songs. After that, I'd like to try a little collaborative filtering with a few fake users' listening histories, to compare "songs like the ones you like" with "songs people like you like."

### Responsible AI Reflection and AI Collaboration

I used AI as a coding and brainstorming aid, not as the source of truth for results. **Suggestion accepted:** I adopted the suggestion to add adversarial profiles for conflicting preferences, unknown labels, messy casing, out-of-range values, and empty input. These cases exposed behavior that the happy-path profiles did not, and I checked the resulting rankings and safeguards by running the code and tests.

**Suggestion revised/rejected:** I tested a weight-only proposal to reduce genre's influence and increase energy's. It changed some middle ranks but left the conflicting profile's top pick unchanged, and the temporary weights broke tests that define the baseline scoring contract, so I reverted the change. I kept a more constrained alternative in the agent: it can switch to a known scoring strategy when the bias check identifies label-over-sound, and it keeps the revision only when the reliability rule supports it.

The system remains limited by its 18-song hand-labeled catalog, exact label matching, and lack of real listener feedback. Its reliability score is self-assessed from fit, explanation validation, and detected flags; it is not a measure of satisfaction or fairness in a real population. Retrieval is over a small curated knowledge base, and the system does not understand lyrics or learn from listening history.
