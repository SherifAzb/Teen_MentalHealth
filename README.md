# Teen Mental Health and Social Media Dashboard

An Excel dashboard built on 1,200 rows of teenage survey data. It looks at whether sleep, daily social media hours, screen time before bed, platform use, physical activity and social interaction line up with stress, anxiety, addiction and academic performance.

The repo holds one workbook, so the whole analysis is Excel: one data sheet, one sheet of pivot summaries and a dashboard of charts.

## Data

`Teen_MentalHealth.xlsx`, sheet `Teen_Mental_Health_Dataset`: 1,200 rows and 13 columns.

- `age` 13 to 19, average 15.9; `gender` 615 male, 585 female.
- `platform_usage`: Instagram 411, TikTok 398, both 391.
- `daily_social_media_hours` 1 to 8, average 4.5; `sleep_hours` 4 to 9, average 6.5; `screen_time_before_sleep` 0.5 to 3, average 1.7.
- `academic_performance` 2 to 4, average 3.0; `physical_activity` 0 to 2; `social_interaction_level` low 415, medium 416, high 369.
- `stress_level` and `anxiety_level` 1 to 10, averages 5.5 and 5.6; `addiction_level` 1 to 10, average 5.6.
- `depression_label` is 1 on 31 of the 1,200 rows.

## The dashboard

The `Dashboard` sheet holds seven charts, titled in the file:

- High Stress Levels Linked to Sleep Deprivation (< 5 hrs)
- Academic Performance Declines as Nighttime Screen Time Increases
- TikTok Users Report Higher Anxiety Compared to Instagram
- Depression X media hours
- Average anxiety/stress level by gender
- Physical Activity Acts as a Buffer Against High Stress
- High Social Interaction Correlation with Increased Social Anxiety

The charts read from the `Pivots` sheet, which holds seven pivot summaries: stress and anxiety by sleep hours, average academic performance by screen time before sleep, average anxiety and depression by platform, depression total by daily social media hours, average anxiety and stress by gender, average stress by physical activity, and average stress and addiction by social interaction level. A slicer on the dashboard filters the charts.

The chart titles state the readings the author drew from the pivots; they are the author's interpretation of the data, not results computed in a separate model.

## Files

| Sheet | What it is |
| --- | --- |
| `Dashboard` | Seven charts and a slicer |
| `Pivots` | Seven pivot summary tables behind the charts |
| `Teen_Mental_Health_Dataset` | The data, 1,200 rows and 13 columns |

## How to open it

Excel, or pandas with `openpyxl` for the data sheet. The dashboard is a set of native Excel charts, so it opens and stays live in Excel and in LibreOffice; the pivot tables refresh from the data sheet.
