# mymusicdata: When Do I Get Bored of a Song?

**Tunahan Aslantürk** · Sabancı University · DSA210 Introduction to Data Science · Fall 2026 term project

I analyse one year of my own Spotify history to see when I skip songs, and whether my playlists have different listening habits.

> **Research question:** Does hearing the same song repeatedly make me more likely to skip it, and do skipping and listening hours differ between my playlists?

**Short answer:** Yes. Following the same 121 songs over time, my skip rate rises from 32% (plays 1-10) to 49% (plays 51-100). Playlists also differ, but by less.

![Skip rate by play number](figures/skip_by_play_number.png)

## Motivation

My first idea was to compare the tempo and rhythm of my playlists. The Spotify export does not include tempo or BPM, so I changed the question to one the data can answer: how my behaviour towards a song changes as I keep replaying it.

## Data

My own Spotify account data export, 25 December 2025 to 25 December 2026.

| File | Used for |
|---|---|
| `StreamingHistory_music_*.json` | 31,782 music plays: song, artist, end time, time played |
| `StreamingHistory_podcast_0.json` | Podcast plays, kept in the merged table but not in the tests |
| `Playlist1.json` | 34 playlists and the date each song was added |
| `YourLibrary.json` | 973 liked songs |

The files are merged by song name and artist into one table with one row per play.

**The raw data is not in this repository** because it contains personal listening times.

## Hypotheses

| | Null hypothesis | Alternative |
|---|---|---|
| **H1** | Within a song, skipping does not depend on how many times I have played it | Skipping rises with repeated plays |
| **H2** | My playlists are listened to at the same hours | At least one playlist has different hours |
| **H3** | Skip rate is the same across playlists | Skip rate differs between playlists |

A **skip** is a play shorter than 30 seconds. The export has no skip column, so this is a proxy.

## Method

1. **Cleaning:** convert UTC to Istanbul time, check for duplicates and missing values.
2. **Features:** play number, listening session, position in the session, previous skip, time of day.
3. **Exploration:** top artists and songs, hourly pattern, busiest 4-hour window of each playlist.
4. **Tests:** Wilcoxon signed-rank test, permutation tests, and a regression with song, month and time-of-day controls.
5. **Prediction:** logistic regression and random forest, trained on the first 80% of the year and tested on the last 20%.

## Results

| | Result | Size of the effect |
|---|---|---|
| **H1** | H0 rejected (Wilcoxon p = 0.007, permutation p < 0.001) | Doubling the plays adds about 3.7 percentage points to skipping |
| **H2** | H0 rejected (permutation p < 0.001) | Small: Cramér's V = 0.09 |
| **H3** | H0 rejected (permutation p < 0.001) | Small to moderate: Cramér's V = 0.15; from 37% (Yazlıkçılık 101) to 63% (Memolitto) |

H1 also holds when a skip is defined as under 10 or under 60 seconds.

**Why the grey line in the first chart is misleading:** across all songs, skipping seems to fall with more plays. Songs I dislike disappear early, so only favourites reach high play numbers. Following the same songs reverses the pattern.

![When each playlist's songs are played](figures/playlist_hours.png)

### Can a skip be predicted before the song starts?

| Model | Accuracy | F1 | ROC AUC |
|---|---|---|---|
| Baseline (always "skip") | 0.587 | 0.740 | 0.500 |
| Logistic regression | 0.678 | 0.718 | 0.740 |
| Random forest | 0.683 | 0.722 | 0.743 |

Whether I skipped the previous song and how often I skipped this song before are the strongest signals. Listening time is not used as an input, because the skip label is calculated from it.

![What the random forest relies on](figures/feature_importance.png)

## Limitations

- This is one person's data and does not generalise to other listeners.
- A play under 30 seconds is not always a deliberate skip.
- Plays before 25 December 2025 are missing, so "play 1" is often not the true first play.
- H1 uses songs with at least 50 plays, which can make their early skip rate look low.
- Spotify does not record which playlist a play came from. "Playlist" means the song belongs to it.
- The hypotheses were chosen after a first look at the same data, so they need confirming on new data.
- The results show an association, not proof that repetition causes skipping.

## How to run

1. Request your data from Spotify's account privacy page.
2. Open `Spotify_Skip_Analysis.ipynb` in Google Colab.
3. Choose **Runtime > Run all** and upload the files listed under *Data*.

To run it locally, use `pip install -r requirements.txt` and put the JSON files next to the notebook.

## Repository

```
├── Spotify_Skip_Analysis.ipynb   # full analysis with outputs
├── figures/                      # charts used in this README
├── requirements.txt
├── AI_USAGE.md                   # how AI tools were used
└── README.md
```
