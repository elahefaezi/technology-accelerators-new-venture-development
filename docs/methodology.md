# Research Methodology

## Research title

**Technology Accelerators and New Venture Development: A Quantitative
Case Study of Knowledge-Based Companies in Khorasan Razavi, Iran**

## Research purpose and design

The thesis characterizes the study as applied research and uses a
descriptive-survey design. It examines the relationship between
technology accelerators and new venture development among
knowledge-based companies in Khorasan Razavi Province, Iran.

## Study population and setting

The target population consisted of chief executive officers and senior
managers of knowledge-based companies located in science and technology
parks, university growth centers, and selected technology and industrial
parks in Khorasan Razavi Province.

The thesis reports a population size of **496**, based on official
inquiries to the knowledge-based companies assessment system and the
Khorasan Science and Technology Park secretariat during the Iranian
calendar period 1404--1405.

The study setting included three main clusters / strata: 1. Khorasan
Science and Technology Park, including its specialized campuses. 2.
University growth centers, including centers associated with Ferdowsi
University, Mashhad University of Medical Sciences, and Islamic Azad
University of Mashhad. 3. Selected technology and industrial parks,
including Toos, Kalat, and Neyshabur.

## Sample size and sampling

The thesis reports that Cochran's formula produced an initial sample
estimate of **217**. An additional 20% was added to allow for possible
non-response or incomplete questionnaires, resulting in a planned final
sample of **260**.

The reported sampling approach was proportional stratified-cluster
random sampling. The population was divided into clusters/strata
according to institutional setting and geographical distribution. Sample
allocations were calculated proportionally, and managers were selected
from within the clusters using a table of random numbers.

**Documentation note:** The thesis describes the final sample as 260.
This repository reports the figure as documented and does not
independently verify response rates or the final number of usable
questionnaires.

## Data collection instrument

Data were collected using a 36-item questionnaire: - 20 items measured
technology accelerators across five dimensions. - 16 items measured new
venture development across four dimensions. - Each dimension contained
four items.

The thesis reports that instrument validity was reviewed by professors
and subject-matter experts.

## Reliability

A preliminary set of 30 questionnaires was distributed for reliability
assessment. Cronbach's alpha was calculated using SPSS. The thesis
reports an overall alpha of **0.933** for technology accelerators and
**0.799** for new venture development. Dimension-level coefficients are
documented in `../framework/variables_and_dimensions.md`.

These are the reliability values reported in the source documents; this
repository does not recalculate them because item-level responses are
unavailable.

## Statistical analysis

The thesis reports using **SPSS version 25** for descriptive statistics,
including frequency, mean, and standard deviation, and inferential
analyses, including correlation, regression, and analysis of variance
(ANOVA). Simple linear regression was used to test the main hypothesis
and the reported sub-hypotheses.

For the main regression model, the thesis reports: - Sample size: 260 -
R = 0.772 - R² = 0.597 - Adjusted R² = 0.595 - F(1, 258) = 423.014, p \<
0.001 - Standardized beta = 0.772 - Unstandardized B = 0.564 - Standard
error for B = 0.027 - t = 20.567, p \< 0.001

The reported adjusted R² indicates that the model accounted for 59.5% of
the variance in the new venture development measure in this sample.

## Research limitations reported in the thesis

1.  **Self-reporting bias:** The Likert-scale questionnaire may
    introduce perceptual or socially desirable response bias.
2.  **Limited generalizability:** The study focuses on knowledge-based
    companies located in or graduated from accelerators in Khorasan
    Razavi; results should not automatically be generalized to other
    provinces or the entire national ecosystem.
3.  **Cross-sectional design:** Data were collected at one point in
    time, limiting strong causal conclusions about long-term venture
    development, commercialization, and survival.
4.  **Limited access to objective financial data:** Confidentiality and
    managers' reluctance to disclose financial information meant that
    perceived success in attracting investment was used instead of
    absolute financial figures.
5.  **External contextual factors:** Macroeconomic conditions,
    inflation, and changes in support regulations were outside the
    researcher's control and may also affect venture outcomes.

## Data availability and reproducibility statement

The respondent-level raw dataset and original SPSS `.sav` file are not
available for this repository. Consequently: - The original SPSS
analyses cannot be independently rerun. - Cronbach's alpha coefficients
cannot be recalculated from item-level data. - Regression models cannot
be independently reproduced from respondent-level observations. - A
Python notebook may visualize or check arithmetic based on published
summary statistics, but it must not be described as a replication of the
original statistical analysis. - No synthetic or simulated observations
will be presented as original study data.

This project is a **research documentation and published-results
visualization project**, not a statistical replication package.
