# Early Childhood Education by Television: Lessons from Sesame Street
- [Abstract](##Abstract)
- [Introduction and Literature](##Introduction)
- [Background](##Background)
- [Methods and Data](##MethodsandData)
- [Results](##Results)
- [Conclusions](##Conclusions)

## Abstract

- RQ: Is *Sesame Street* programming content affect children's early school attainment, ultimate educational attainment, and labor market outcomes?
- Methodology: 
- Results: Watching the show brought with it a sizable increase in test scores: relative increase in grade-in-age status.
    - The effect is more pronounced for boys and black, non-Hispanic children.
    - The show accomplished that at a cost of around $5 per child per year.

## Introduction


## Background

## Methods and Data

### Empirical Specifications

- Two exogenous variation: across cohorts and geography in exposure to *Sesame Street* programming.

$$
\begin{align}
\text{Outcome}_{ijc} = \beta_0 + \beta_1 \times & (\text{preschool69} _ {ic} \times \text{SSCov} _ j) + \beta_2 \text{Policy} _ {jc} \\\\
& + \beta_3 X _ {ijc} + \gamma _ c \times \gamma _ s + \delta _ j + \epsilon _ {ijc}
\end{align}
$$

$$
\begin{align}
\text{Outcome}_{ijc} = \beta_0 + \sum _ {c = 1967/1968} ^ {1973/1974} \beta_c & \times (\gamma _ c \times \text{SSCov} _ j) + \beta_2 \text{Policy} _ {jc} \\\\
& +\beta_3 X _ {ijc} + \gamma _ c \times \gamma _ s + \delta _ j + \epsilon _ {ijc}
\end{align}
$$

Equation (1)
    - $\text{Outcome}_{ijc}$ educational and labor market outcomes for individual $i$, in county $j$, in cohort $c$.
    - $\text{preschool69} _ {ic}$: cohorts of preschool age when the show began.
    - $\gamma _ s$: state fixed effects.
    - $\text{Policy} _ {jc}$: potential changes that could lead to an omitted variable bias:
        - Food Stamp Program between 1961 and 1975.
        - Head Start expenditures in 1968 and 1972.
    - All reported standard errors are clustered at the country level.

## Results

## Conclusions