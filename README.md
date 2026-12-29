# Campus Climate and Sexual Misconduct at a Four-Year Undergraduate Institution

**Findings from a 2024 survey and a comparison with 2022**

*Author: Sheila Asopjio. Anonymized version: the institution is not named, and identifying details (survey names, exact sample sizes, response rate) are omitted or rounded. No data are included in this repository.*

## Abstract

**Background.** Sexual misconduct surveys are a main source of evidence on student safety, but results are hard to compare across years when instruments change. **Methods.** We analyzed a 2024 survey of about 380 undergraduates at a four-year institution in the United States and compared selected items with a 2022 survey of the same population (about 390 respondents). Prevalence used valid denominators; group differences used chi-square, Fisher and Kruskal-Wallis tests with Holm correction; 2022 vs 2024 differences used two-proportion z-tests. **Results.** Among students who answered the screening question, 57.6% reported sexual or gender-based harassment in the last 12 months, and 62.7% reported at least one of four screened behaviors (harassment, stalking, partner violence, sexual violence). Harassment was reported by 89.3% of gender-diverse students, 59.7% of women and 39.5% of men (chi-square = 22.0, p < .001). Agreement with "I feel safe on campus" fell from 78.6% to 72.3% between 2022 and 2024 (difference -6.4 points, 95% CI -12.6 to -0.1, p = .046). **Conclusions.** Harassment is widespread and unevenly distributed. Only a few items are comparable across the two surveys, which limits what can be said about trends.

## Introduction

Campus climate surveys give institutions a view of experiences that rarely reach formal reporting channels. They are most useful when they can be repeated: a single estimate says where a campus stands, and two estimates say whether it is moving. In practice, instruments change between waves. Wording, recall period and skip logic differ, and aggregated reports can replace respondent-level data. This paper analyzes a 2024 survey at one four-year undergraduate institution, asks what the data show about safety and experiences of misconduct, and examines which items can be compared fairly with a 2022 survey.

## Methods

### Data

The 2024 file contained respondent-level data for about 380 undergraduates and more than 500 columns. The survey used four behavior-specific screening questions (harassment, stalking, partner violence, sexual violence) covering the last 12 months. Detailed follow-up questions were asked only of respondents who agreed to continue. The 2022 data came from an aggregated frequency report of a national consortium survey of the same institution (about 390 respondents per item), with results by women and men.

### Measures and analysis

Safety and attitude items used a five-point agreement scale; "agree" means agree or strongly agree. "Prefer not to respond" and blanks were excluded, and each percentage uses the respondents who answered that question. Proportions have Wilson 95% confidence intervals. Group differences in prevalence used chi-square tests (Fisher's exact test, simulated, when expected counts were below 5) with Cramer's V; ordinal ratings used Kruskal-Wallis and Mann-Whitney tests with epsilon-squared and rank-biserial effect sizes; p-values were Holm-adjusted within families of tests. A logistic regression modeled harassment by gender, entry cohort and housing. For 2022 vs 2024, we compared only items with identical wording using two-proportion z-tests with Wald intervals on the difference. Analyses were run in R and key results were reproduced independently in Python.

## Results

### Perceived safety

Overall, 72.3% of students (95% CI 67.3 to 76.8) agreed that they feel safe on campus. Agreement was lower for safety from sexual harassment (63.5%), sexual assault or abuse (64.0%) and stalking (65.8%), and higher for dating or domestic violence (76.3%). Safety ratings differed by gender (Kruskal-Wallis H = 19.7, p < .001, epsilon-squared = .06): mean ratings were 4.17 for men, 3.86 for women and 3.39 for gender-diverse students.

### Experiences in the last 12 months

| Screen | Answered | Yes | % (95% CI) |
|---|---|---|---|
| Harassment | 295 | 170 | 57.6 (51.9 to 63.1) |
| Stalking | 287 | 52 | 18.1 (14.1 to 23.0) |
| Partner violence | 285 | 27 | 9.5 (6.6 to 13.4) |
| Sexual violence | 283 | 23 | 8.1 (5.5 to 11.9) |
| Any of the four | 295 | 185 | 62.7 (57.1 to 68.0) |

About 90 respondents answered none of the screens, so these percentages describe the respondents who did. Only 32 of the 170 students reporting harassment continued to follow-up questions, so follow-up findings, such as disclosure to others (24 of 34 respondents), are not representative of all affected students.

### Differences by gender

Harassment was reported by 89.3% of gender-diverse students (25 of 28), 59.7% of women (111 of 186) and 39.5% of men (30 of 76): chi-square(2) = 22.0, p < .001, Cramer's V = .28, with every pairwise difference significant after Holm correction. In the adjusted model, men had lower odds than women (OR 0.42, 95% CI 0.24 to 0.73) and gender-diverse students higher odds (OR 4.36, 95% CI 1.25 to 15.2); students who entered more recently (OR 0.53) and students living off campus (OR 0.47) also had lower odds. Differences by gender in stalking, partner violence and sexual violence were not significant, but cell counts were small.

### Comparison with 2022

| Item | 2022 | 2024 | Change (points) | 95% CI | p |
|---|---|---|---|---|---|
| Feel safe, all | 78.6% | 72.3% | -6.4 | -12.6 to -0.1 | .046 |
| Feel safe, women | 77.1% | 73.7% | -3.4 | -11.1 to 4.4 | .39 |
| Feel safe, men | 84.0% | 79.8% | -4.2 | -15.1 to 6.7 | .45 |
| Students would support a person who reports | 73.0% | 68.3% | -4.7 | -12.2 to 2.9 | .22 |

Gender-diverse students could not be compared because the 2022 report did not present them separately in a usable group. Other topics were not comparable. Sexual assault was asked about the whole time at the institution in 2022 (8.6%) and about the last 12 months in 2024 (8.1% on the sexual violence screen); harassment used a frequency scale in 2022 and a yes/no screen in 2024; and education received on reporting is not the same construct as knowing where to report.

## Discussion

Three findings stand out. First, harassment is common: a majority of respondents who answered the screen reported it. Second, the burden is unequal, with gender-diverse students reporting the highest prevalence and lowest sense of safety. Third, the decline in perceived safety since 2022 is small and borderline; the interval nearly includes zero, and no gender subgroup changed significantly. We therefore describe it as a signal to monitor, not a confirmed trend.

These results suggest priorities for the institution: support developed with gender-diverse students, attention to the reporting climate (about 32% did not agree that peers would support someone who reports), and prevention aimed at harassment. A further lesson concerns measurement: keeping wording, recall period and respondent-level data stable across waves would make future trends interpretable.

### Limitations

The survey was voluntary and self-reported, so non-response bias is possible. The gender-diverse group was small (28 on the harassment screen), giving wide intervals. Follow-up questions reached only willing respondents. The 2022 data were aggregated, and instruments differed between years. The design is cross-sectional, so associations should not be read as causes.

## Conclusion

At this institution, experiences of sexual harassment are widespread, concentrated among gender-diverse students and women, and accompanied by modestly lower feelings of safety than in 2022. Because only a handful of items are comparable across the two surveys, claims about change should be made carefully, and future surveys should be designed so that change can be measured.

## Data availability and note on anonymization

The institution, the survey instruments by name, exact sample sizes and response rates are withheld to protect the identity of the institution and its students. No respondent-level data are shared.
