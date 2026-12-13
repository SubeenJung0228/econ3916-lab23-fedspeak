# Reading the Fed: FOMC Minutes as Data

## Objective

I wanted to find out whether simple text-mining methods applied to FOMC minutes can track the Federal Reserve's tone and uncertainty over time.

## Methodology

- I loaded the minutes of 243 FOMC meetings, from February 2000 to July 2026.
- I cleaned the text: I made it lowercase, kept only letters, removed stop words and reduced words to their dictionary form.
- I built a TF-IDF matrix of 243 documents by 5,000 terms and ranked terms by their average TF-IDF score.
- I scored each meeting's net sentiment and uncertainty using short word lists in the style of Loughran-McDonald.
- I plotted both scores over time and marked four events: 2008–09, 2013, 2020 and the 2022 tightening.
- I wrote a function, `tfidf_score()`, that computes the TF-IDF score of a word in a document directly from the formula.
- For the challenge, I split the meetings into two groups, before and after March 2020, and compared their mean scores and the share of meetings with net sentiment below zero.

## Key Findings

- **Top terms:** The terms with the highest average TF-IDF were *messrs*, *july*, *loan*, *january* and *october*. Most of these are names of months or forms of address, not policy words. This suggests that a stop-word list built for this kind of document would help.
- **Sentiment across all meetings:** Mean net sentiment was 0.007020. The most negative meeting was 2008-12-16.
- **Events:** Net sentiment fell below zero in 2008–09 and hit its lowest point on 2008-12-16. The other events did not show up the way I expected. Uncertainty did not rise in 2013 or 2020, and net sentiment stayed positive during the 2022 tightening. My short word lists picked up the financial crisis but missed these later periods.
- **TF-IDF by hand:** My `tfidf_score()` function gave "coronavirus" a score of 0.01852 in the 15 March 2020 minutes.
- **Before and after March 2020 (Challenge):**

  | | Before March 2020 | After March 2020 |
  |---|---|---|
  | Meetings | 190 | 53 |
  | Mean net sentiment | 0.008107 | 0.003127 |
  | Share of meetings below zero | 14.2% | 30.2% |
  | Mean uncertainty | 0.021894 | 0.021087 |

  After March 2020, net sentiment was lower on average and more than twice as many meetings fell below zero. Mean uncertainty fell slightly, which matches what I saw in the plot: my uncertainty score did not rise in 2020.
