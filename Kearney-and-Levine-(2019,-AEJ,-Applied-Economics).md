# Early Childhood Education by Television: Lessons from Sesame Street
- [Abstract](#Abstract)
- [Introduction and Literature](#Introduction)
- [Background](#Background)
- [Methods and Data](#Methods-and-Data)
- [Results](#Results)
- [Conclusions](#Conclusions)

---

# Abstract

- **RQ**: Is *Sesame Street* programming content affect children's early school attainment, ultimate educational attainment, and labor market outcomes?
- **Methodology**: DID using the exogenous variation in exposure to *Sesame Street* programming.
- **Results**: Watching the show brought with it a sizable increase in test scores: relative increase in grade-in-age status.
    - The effect is more pronounced for boys and black, non-Hispanic children.
    - The show accomplished that at a cost of around $5 per child per year.
---

# Introduction

- Early childhood education
    - To improve subsequent life outcomes, several policies have received attention.
        - Perry Preschool, Head Start, universal prekindergarten, ...
    - Academic research has generally supported these programmings.
        - Duncan and Magnuson (2013)
- *Sesame Street*

- The purpose of the paper

- Methodological Approach

- Results

# Background

## History of Sesame Street

- Early childhood intervention
    - Cognitive ability is not completely inheritable (Hunt, 1961)
    - Childhood intervention may improve academic preparation among young children.

Following this legacy, *Sesame Street* was proposed in 1967, and first aired on November 10, 1969.

> To foster intellectual and cultural development in preschoolers.
(Cooney, 1967)

- Broadcasts
    - Because of a technical constraint (UHF vs. VHF), only around two-thirds of the population can watch *Sesame Street* on their televisions.
    - Even so, *Sesame Street* became a huge success: roughly 28-36 (33-42)% of those aged from 2 to 5 watched it in 1970 (1971) (Cook et al., 1975).
- Educational content 

- Preschool attendance when *Sesame Street* first aired

## Television Technology / History of UHF

## ETS Study of Sesame Street's Impacts 

## Sesame Street and Head Start

# Methods and Data

## Calculating Sesame Street Coverage Rates
![image](https://user-images.githubusercontent.com/38557098/102451485-e90c8900-407b-11eb-9b72-5aa49b70ac4c.png)


## Empirical Specifications

- Two exogenous variation: across cohorts and geography in exposure to *Sesame Street* programming.

$$
\begin{align}
\text{Outcome} _ {ijc} &= \beta_0 + \beta_1 \times (\text{preschool69} _ {ic} \times \text{SSCov} _ j) + \beta_2 \text{Policy} _ {jc} + \beta_3 X _ {ijc} + \gamma _ c \times \gamma _ s + \delta _ j + \epsilon _ {ijc} \tag{1} \\\\
\text{Outcome} _ {ijc} &= \beta_0 + \sum _ {c = 1967/1968} ^ {1973/1974} \beta_c \times (\gamma _ c \times \text{SSCov} _ j) + \beta_2 \text{Policy} _ {jc} +\beta_3 X _ {ijc} + \gamma _ c \times \gamma _ s + \delta _ j + \epsilon _ {ijc} \tag{2}
\end{align}
$$

- Equation (1)
    - $\text{Outcome}_{ijc}$ educational and labor market outcomes for individual $i$, in county $j$, in cohort $c$.
    - $\text{preschool69} _ {ic}$: cohorts of preschool age when the show began.
    - $\gamma _ s$: state fixed effects.
    - $\text{Policy} _ {jc}$: potential changes that could lead to an omitted variable bias:
        - Food Stamp Program between 1961 and 1975.
        - Head Start expenditures in 1968 and 1972.
    - All reported standard errors are clustered at the country level.

- Equation (2)
    - Allowing for the effect of *Sesame Street* coverage to vary across birth cohorts.
    - They also estimate models separately by race/ethnicity and gender.

- Measure of interest: Access to *Sesame Street* broadcasting.
    - Not actual viewership
    - Thus, the approach identifies an "intent-to-treat."

# Results

# Conclusions

---
# Reference
Kearney, Melissa S., and Phillip B. Levine. 2019. "Early Childhood Education by Television: Lessons from Sesame Street." American Economic Journal: Applied Economics, 11 (1): 318-50.

DOI: [10.1257/app.20170300](https://www.aeaweb.org/articles?id=10.1257/app.20170300)

- Access from [here](https://drive.google.com/file/d/1ioRN80-Wt1HEXQsT-02Cv8IQOx4JMTox/view?usp=sharing)