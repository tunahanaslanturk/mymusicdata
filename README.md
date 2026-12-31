# Spotify Skip Analysis

**Tunahan Aslantürk** | Sabancı University | DSA210 Introduction to Data Science, Fall 2026 Term Project

I skip a lot of songs. In this project I look at one year of my own Spotify data to find out why.

## Research Question

**Do I skip a song more as I keep listening to it, and are my playlists different in skip rate and listening hours?**

## Motivation

At first I wanted to compare the rhythm and tempo of my playlists. But the data Spotify gave me does not include tempo, so I changed my question to something my data can answer: when do I get bored of a song?

## Data Source

I requested my personal data from Spotify. It covers 25 December 2025 to 25 December 2026.

| File | What is inside |
|---|---|
| `StreamingHistory_music_0.json` to `StreamingHistory_music_3.json` | 31,782 plays: song, artist, end time and time played |
| `Playlist1.json` | My 34 playlists and their songs |

The raw data is not in this repository because it is personal.

I count a play as a **skip** if it is shorter than 30 seconds.

## Hypotheses

- **H1:** I skip the same song more after I have played it many times.
- **H2:** My playlists have different skip rates.
- **H3:** My playlists are listened to at different times of the day.

## Project Steps

1. **Cleaning:** I merged the files, checked for missing values and duplicates, and changed the time to Turkey time.
2. **Exploratory analysis:** top artists, top songs, listening hours, days and playlists.
3. **Hypothesis tests:** paired t-test for H1, Kruskal-Wallis test for H2 and H3.
4. **Machine learning:** Logistic Regression and Random Forest to predict if I will skip a song.

## Findings

I listened to 673 hours of music, and 52.4% of my plays were skips. My top artist is Motive with 71.5 hours.

### Do I get bored of a song?

I followed the 121 songs that I played at least 50 times:

| Which play | Skip rate |
|---|---|
| 1-10 | 32% |
| 11-25 | 32% |
| 26-50 | 38% |
| 51-100 | 49% |

### Test results

| Hypothesis | Test | p-value | Result |
|---|---|---|---|
| H1 | Paired t-test (plays 1-10 and 26-50) | 0.007 | Supported |
| H2 | Kruskal-Wallis | < 0.0001 | Supported |
| H3 | Kruskal-Wallis | < 0.0001 | Supported |

Memolitto is the playlist I skip the most, and I rarely listen to it in the evening.

### Can a model guess my skips?

| Model | Accuracy | ROC AUC |
|---|---|---|
| Always guessing "skipped" | 0.587 | 0.500 |
| Logistic Regression | 0.649 | 0.693 |
| Random Forest | 0.653 | 0.696 |

Only partly. The most useful information is whether I skipped the song before.

## Limitations

- This is only my data, so I can't generalise it to other people.
- Less than 30 seconds does not always mean that I skipped on purpose.
- My data starts on 25 December 2025, so "first play" may not be the real first play.
- For H1 I only used songs with 50 or more plays, so these are mostly songs I like.
- Spotify does not tell which playlist a song was played from. I only know that the song is in that playlist.
- I looked at the data before choosing my hypotheses.
- These tests show a relationship, they do not prove the reason.

## How to Run

1. Download your own data from Spotify's account privacy page.
2. Put the JSON files in the same folder as `Spotify_Skip_Analysis.ipynb`.
3. Install the libraries: `pip install pandas numpy matplotlib seaborn scipy scikit-learn`
4. Run the cells one by one.
