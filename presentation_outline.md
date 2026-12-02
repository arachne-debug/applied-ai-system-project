# VibeMatch Presentation Outline (6 Minutes)

## 0:00-0:45 | The Problem

Introduce the original Music Recommender Simulation from Modules 1-3. Explain that it ranks a small catalog using stated genre, mood, and audio-feature preferences, and that the goal is transparent, inspectable recommendations rather than opaque personalization.

## 0:45-1:30 | Architecture

Show [`diagrams/system_diagram.mmd`](diagrams/system_diagram.mmd). Trace the CSV and profile through the scorer. Then point out the agent path: retrieval, explanation validation, bias checks, reliability scoring, and a bounded revision loop. Mention automated tests and the evaluator as separate checks.

## 1:30-3:15 | Live Demo

Run the clear-match baseline:

```bash
python -m src.main --profile "High-Energy Pop" -k 1
```

Show *Sunrise City* at 97.97 and its score breakdown. Then run the conflicting profile:

```bash
python -m src.main --agent --profile conflicting
```

Show the `label_over_sound` flag, accepted switch to energy-focused mode, and reliability increase from 0.56 to 0.73.

## 3:15-4:15 | Guardrails and Evaluation

Run `python -m src.main --agent --profile "Unknown Labels"`. Show that absent labels are named, weak-match flags are reported, and reliability falls to 0.00 rather than claiming a strong match. Mention that the CLI still fills five slots, which is a known limitation. Briefly show `python -m src.main --evaluate` for baseline-versus-agent metrics.

## 4:15-5:15 | Design Choices and Trade-Offs

Explain deterministic local scoring and templated retrieval: no API key or opaque text generation, but limited language flexibility and no learning from user history. Describe the small catalog, exact labels, and self-assessed reliability as limits.

## 5:15-6:00 | What I Learned

Close with the conflicting profile: the code initially followed its weights but missed the likely intent. Explain how tests surfaced edge cases, why the agent's improvement does not prove real listener satisfaction, and what you would change next (partial label credit, broader data, and an honest no-good-match response).