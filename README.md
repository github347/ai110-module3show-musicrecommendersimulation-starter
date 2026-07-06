# 🎵 Music Recommender Simulation

## Weekly TF Task 6

The core concept students needed to understand is the transformation of data into predictions, distinguishing between input features, user preferences, and ranking algorithms. Students are most likely to struggle in finding some good weights for their model, each change can affect the outcome of the predictions. The AI was helpful in implementing the functions based on the requirements. However, I had to correct in to the value returned from the score_songs function so that it could have the explanation. One way I would guide a student without giving the answer is to encourage them to keep the model testing close to their preferences and what they expect while troubleshooting, it’s way harder if you don’t even know what is supposed to be.


## Project Summary

In this project you will build and explain a small music recommender system.

Your goal is to:

- Represent songs and a user "taste profile" as data
- Design a scoring rule that turns that data into recommendations
- Evaluate what your system gets right and wrong
- Reflect on how this mirrors real world AI recommenders

Replace this paragraph with your own summary of what your version does.

---

## How The System Works

Real-work recommendations work by what "people like you" enjoy (collaborative filtering) and what the content itself "is" like (content‑based filtering).


This recommender uses **content-based filtering** — it scores every song against a single user profile and returns the top K matches. There is no "people like you" component; the system only looks at the song's own attributes.

### Song Features

Each `Song` in `data/songs.csv` carries ten attributes:

| Attribute | Type | Role |
| --- | --- | --- |
| `genre` | categorical | matched against user's favorite genre |
| `mood` | categorical | matched against user's current mood |
| `energy` | float 0–1 | compared to user's target energy level |
| `acousticness` | float 0–1 | matched to user's acoustic preference |
| `tempo_bpm`, `valence`, `danceability` | float | available for future scoring extensions |

### User Profile

A `UserProfile` stores four fields:

- `favorite_genre` — the genre the user prefers long-term
- `favorite_mood` — the mood that fits their current context
- `target_energy` — how high-energy they want the music right now
- `likes_acoustic` — boolean preference for acoustic vs. produced sound

### Algorithm Recipe

For every song in the catalog, the recommender computes a score using a weighted sum:

```text
score = (0.35 × mood_score)
      + (0.25 × genre_score)
      + (0.25 × energy_score)
      + (0.15 × acoustic_score)
```

Each sub-score is calculated as follows:

| Sub-score | Formula |
| --- | --- |
| `mood_score` | `1.0` if `song.mood == user.favorite_mood`, else `0.0` |
| `genre_score` | `1.0` if `song.genre == user.favorite_genre`, else `0.0` |
| `energy_score` | `1.0 - abs(song.energy - user.target_energy)` |
| `acoustic_score` | `song.acousticness` if `likes_acoustic` else `1.0 - song.acousticness` |

After all songs are scored, the list is sorted by score descending and the top `k` results are returned with a plain-language explanation of why each song matched.

**Weight rationale:** Mood carries the highest weight (0.35) because it reflects *current context* — why someone is listening right now. Genre (0.25) is a strong but more stable long-term preference. Energy (0.25) is a precise numeric signal that bridges the two categorical fields. Acousticness (0.15) acts as a tiebreaker for otherwise close matches.

### Data Flow Diagram

```mermaid
flowchart TD
    A([User Preferences\ngenre · mood · energy · likes_acoustic]) --> B

    subgraph LOAD ["Load Phase"]
        B[Read songs.csv] --> C[Parse each row\ninto Song dict]
    end

    C --> D

    subgraph LOOP ["Score Loop — runs once per song"]
        D{More songs?} -->|Yes| E[Pull next Song]
        E --> F1[mood_score\n× 0.35]
        E --> F2[genre_score\n× 0.25]
        E --> F3[energy_score\n× 0.25]
        E --> F4[acoustic_score\n× 0.15]
        F1 & F2 & F3 & F4 --> G[Sum → final score ∈ 0–1]
        G --> H[Append song · score · explanation\nto scored list]
        H --> D
    end

    D -->|No more songs| I

    subgraph RANK ["Rank Phase"]
        I[Sort scored list\nby score descending] --> J[Slice top K]
    end

    J --> K([Output: Top K Recommendations\nprinted with score + explanation])
```

### Expected Biases

| Bias | Why it happens | Effect |
| --- | --- | --- |
| **Mood lock-in** | Mood is binary (exact match or zero). No partial credit for similar moods. | Songs with a close-but-not-identical mood (e.g. `relaxed` vs. `chill`) are heavily penalized regardless of how well everything else fits. |
| **Genre favoritism** | Genre is also binary, awarding nothing to adjacent genres. | A user who likes `pop` will never surface `indie pop` or `synthwave` unless genre scoring is extended with a similarity map. |
| **Popularity-blind** | The catalog is small and hand-curated, not drawn from real listening data. | Genres and moods that happen to have more songs in the CSV will statistically appear more often in top-K results. |
| **Static profile** | The `UserProfile` does not change between sessions. | The system cannot adapt if a user's mood shifts mid-listen or if they grow tired of a genre over time. |
| **Energy-skew for acoustic users** | `acoustic_score` rewards high acousticness regardless of energy level. | A user who `likes_acoustic = True` and `target_energy = 0.9` could receive quiet, slow songs that feel tonally wrong even at a high score. |

---


## Preview 

### Phase 3 Screenshot

![Phase 3 Top Recommendations](diagrams/Phase%203%20Top%20Recommendation%20v1.0.png)

### Phase 4 Screenshot

![Phase 4 Step 1 A](diagrams/Phase%204%20Step%201%20A.png)
![Phase 4 Step 1 B](diagrams/Phase%204%20Step%201%20B.png)
![Phase 4 Step 1 C](diagrams/Phase%204%20Step%201%20C.png)

## Getting Started

### Setup

1. Create a virtual environment (optional but recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Mac or Linux
   .venv\Scripts\activate         # Windows

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the app:

```bash
python -m src.main
```

### Running Tests

Run the starter tests with:

```bash
pytest
```

You can add more tests in `tests/test_recommender.py`.

---

## Sample Recommendation Output

Paste a sample of your recommender's output here as a text block so a reader can see what it produces:

```
# e.g.:
# User profile: genre=indie, mood=chill, energy=low
# Recommendations:
#   1. ...
#   2. ...
#   3. ...
```

**Screenshot or video** *(optional)*: <!-- Insert a screenshot or demo video link here -->

---

## Experiments You Tried

Use this section to document the experiments you ran. For example:

- What happened when you changed the weight on genre from 2.0 to 0.5
- What happened when you added tempo or valence to the score
- How did your system behave for different types of users

---

## Limitations and Risks

Summarize some limitations of your recommender.

Examples:

- It only works on a tiny catalog
- It does not understand lyrics or language
- It might over favor one genre or mood

You will go deeper on this in your model card.

---

## Reflection

Read and complete `model_card.md`:

[**Model Card**](model_card.md)

Write 1 to 2 paragraphs here about what you learned:

- about how recommenders turn data into predictions
- about where bias or unfairness could show up in systems like this



