# Netflix Movies and TV Shows: Formulas and Pivot Tables

This is Week 2 of my internship project on the Netflix titles dataset from Kaggle. In Week 1 I cleaned the data. This week I used Excel formulas and pivot tables on the cleaned data to answer five questions about the Netflix catalogue.

**Dataset:** [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) on Kaggle (CC0 public domain)
**Google Sheet:** [Netflix Titles Analysis - Week 2](https://docs.google.com/spreadsheets/d/1oAdWLRP2wEk74giVIG81_ce-0lLXsU_oMJxcK9q7KsQ/edit)

## The data

The cleaned dataset has 8,793 titles (6,128 movies and 2,665 TV shows) that were on Netflix up to September 2021. I added three helper columns to it, all formulas:

| Column | Formula | What it gives |
|---|---|---|
| `year_added` | `=YEAR(G2)` | The year the title was added to Netflix |
| `years_to_netflix` | `=N2-H2` | Years between release and being added |
| `release_decade` | `=INT(H2/10)*10&"s"` | Decade of release, e.g. "1990s" |

## Formulas

There are 17 key numbers, each a live formula, using 15 functions: COUNTA, COUNTIF, COUNTIFS, SUMIF, AVERAGE, AVERAGEIF, MIN, MAX, MINIFS, MAXIFS, INDEX, MATCH, VLOOKUP, IF and RANK. The last column shows the formula behind each number.

![Key numbers with formulas](images/key_numbers.png)

To count countries and genres, I added four COUNTIFs together. That finds a name anywhere in a list like "United States, India", and stops "Germany" from also matching "West Germany".

| Countries (Q2) | Time to reach Netflix (Q5) |
|---|---|
| ![Country counts](images/country_counts.png) | ![Gap by year](images/gap_by_year.png) |

![Genre counts](images/genre_counts.png)

## Pivot tables

| Titles added per year (Q1) | Average movie length by decade (Q4) |
|---|---|
| ![Pivot table: titles by year](images/pivot_titles.png) | ![Pivot table: movie length by decade](images/pivot_length.png) |

- **Pivot table 1:** rows = `year_added`, columns = `type`, values = count of `show_id`
- **Pivot table 2:** filter `type` = Movie, rows = `release_decade`, values = average of `duration_value` and count of `show_id`

## Answers to my five questions

**1. How many titles did Netflix add each year, and did movies or TV shows grow faster?**
Netflix added more titles every year, from 82 in 2015 to 2,013 in 2019, its busiest year. It then added 1,879 in 2020 and 1,498 in 2021, but the 2021 data stops on 25 September. Movies grew faster at first, from 56 in 2015 to 1,422 in 2019. After that, movie additions fell while TV shows held steady at about 590 a year. As a result, TV shows went from 25% of new titles in 2018 to 34% in 2021.

**2. Which 10 countries produce the most titles, and where does India rank?**
The United States leads with 3,683 titles (41.9%). India is second with 1,045 (11.9%). The rest of the top 10 are the United Kingdom (805), Canada (445), France (393), Japan (317), Spain (232), South Korea (231), Germany (226) and Mexico (169).

**3. Which genres are most common, and are they different for movies and TV shows?**
For movies the top genres are International Movies (2,751), Dramas (2,424) and Comedies (1,673). For TV shows they are International TV Shows (1,349), TV Dramas (761) and TV Comedies (574). The top three are the same kind for both. After that, movies have more Documentaries and Action & Adventure, while TV has more Crime and Kids' TV.

**4. Has the average movie length changed between older and newer releases?**
Yes, movies have got shorter. Movies released in the 1970s average 119.2 minutes, those from the 2010s 96.9, and those from the 2020s 93.6. The average across all 6,128 movies is 99.6 minutes.

**5. How long does a title take to reach Netflix, and is that gap getting shorter?**
No, it is getting longer. Titles added in 2015 had come out 1.3 years earlier on average, and by 2021 it was 5.8 years. The share of titles added in the same year they came out fell from 63% in 2015 to about a third in 2017 to 2019. This suggests Netflix added many more older titles as it grew.

## Files

| Path | What it is |
|---|---|
| `excel/Netflix Titles Analysis - Week 2.xlsx` | Workbook with Key_Numbers, two pivot tables, Country_Counts, Genre_Counts, Gap_by_Year and the cleaned data |
| `report/Netflix Formulas and Pivot Tables Report.pdf` | 3-page report (also as `.docx`) |
| `data/netflix_titles_cleaned.csv` | The cleaned data from Week 1 that this analysis uses |
| `images/` | Screenshots of the formulas and pivot tables |

## Tools

Excel formulas and pivot tables, Google Sheets

---
Urmila Sirokha
