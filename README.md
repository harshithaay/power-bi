# power-bi
# Airline passenger experience: Power BI dashboards

Three Power BI dashboards that analyse 4,881 passenger reviews of Emirates, Qatar Airways and Singapore Airlines. They show how passengers feel about each airline, how that changes over time and by cabin class, and which subjects come up in the reviews.

## At a glance

| | Emirates | Qatar Airways | Singapore Airlines |
|---|---|---|---|
| Reviews | 1,539 | 2,368 | 974 |
| Period covered | Dec 2015 to Aug 2024 | Aug 2013 to Mar 2024 | Mar 2016 to Mar 2024 |
| Average rating (out of 10) | 4.82 | **7.31** | 6.54 |
| Average sentiment (-1 to 1) | -0.35 | **0.30** | 0.11 |
| Positive reviews | 33% | **65%** | 56% |
| Dashboard | [Open PDF](Emirates%20-%20passenger%20experience.pdf) | [Open PDF](Qatar%20-%20passanger%20experience.pdf) | [Open PDF](Singapore%20-%20passenger%20experience.pdf) |

## Main findings

Values marked "about" are read from the charts.

### Emirates

<img width="1456" height="827" alt="image" src="https://github.com/user-attachments/assets/10e20264-24e6-4916-8bd8-de8df6fc335f" />


- **Sentiment fell and has not recovered.** It was close to neutral in 2016, dropped to about -0.5 by 2018 and has stayed near that level since.
- **Economy is the weak point.** About 74% of Economy reviews are negative, compared with about 52% in Business and 35% in First.

### Qatar Airways

<img width="1456" height="827" alt="image" src="https://github.com/user-attachments/assets/7814f71b-523d-4240-be2a-065e0fa78361" />

- **It has the best scores of the three, but they are slipping.** Average sentiment peaked at about 0.6 in 2021, then fell to about 0.1 in 2022 and close to 0 in early 2024.
- **Economy and Business passengers express joy equally often** (28% and 27% of reviews). The gap is in the negative emotions: anger, disgust, fear and sadness make up 29% of Economy reviews and 20% of Business reviews.

### Singapore Airlines

<img width="1456" height="827" alt="image" src="https://github.com/user-attachments/assets/caa572d3-7682-4715-9423-50960a329101" />

- **Premium Economy scores lowest.** It is the only cabin with negative average sentiment, and about 57% of its reviews are negative. Two of the 15 review topics are also about Premium Economy.
- **Sentiment hit its lowest point in 2021 (about -0.7) and has recovered since**, although 2021 and 2024 have very few reviews.

### Across the three airlines

- Cancellations, refunds or ticket changes appear as a review topic for every airline.
- Carry-on weight and baggage rules appear as a topic for both Emirates and Qatar Airways.

## What each dashboard contains

| Page | What it shows | Emirates | Qatar Airways | Singapore Airlines |
|---|---|:-:|:-:|:-:|
| Passenger experience | Key figures, sentiment split, reviews per year and the reviews themselves, with filters for date, cabin class and sentiment | ✓ | ✓ | ✓ |
| Trends and cabin classes | Sentiment by year and by cabin, number of reviews by cabin, positive and negative share by cabin | ✓ | ✓ | ✓ |
| Passenger emotions | Reviews by emotion (joy, neutral, sadness, disgust, surprise, fear, anger), also split by cabin | | ✓ | |
| Topic modelling | Main review topics and the words that define them | 15 topics | 20 topics | 15 topics |

## How to view them

Click a PDF link in the first table to open it in GitHub, or download the file for full resolution. The PDFs are static exports, so the filters are visible but cannot be used.

## Limits of the analysis

- People choose to write reviews, so the results describe reviewers and not all passengers.
- The three datasets cover different periods, so comparisons between airlines are indicative.
- Some groups are very small. Qatar Airways has 39 First Class and 8 Premium Economy reviews, for example.
- Sentiment and emotion labels are not always right. One Qatar Airways review rated 10 out of 10 is labelled "disgust".
- Three of the 974 Singapore Airlines reviews are missing from the positive and negative split, which covers 971.
- Topic names were chosen from each topic's top words, and some are marked as tentative. The charts do not show how many reviews belong to each topic.

## Author

**Harshitha Yeduvaka**, MSc International Marketing and Business Development, SKEMA Business School

[Portfolio](https://harshitha-yeduvaka.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/harshithayeduvaka/)

*Not affiliated with or endorsed by the airlines. Names and logos belong to their owners.*
