# Household Finance Lab

**Open research on how households make financial decisions — and how changing economic conditions and technology shape those decisions.**

A two-person lab: a household finance researcher and a site reliability engineer. One of us knows what question is worth asking. The other knows how to make the code run, reproducibly, in public.

One of us is Gen X. One of us is Gen Z. That's not a fun fact — it's the research question.

- [Project 01: Two Ways to Get a Zero](https://github.com/household-finance-lab/project-01)
- [Project 02: The Five-Point Difference](https://github.com/household-finance-lab/project-02)
- [Project 03: Cash in Hand, Debt on the Card](https://github.com/household-finance-lab/project-03)
- [Project 04: Same Money, Different Feelings](https://github.com/household-finance-lab/project-04)

---

## The advice gap

The financial advice Gen X grew up on was pretty straightforward. Save more. Get good grades, go to college, the rest follows. Buy the house. Retire.

Then the math changed.

"Save more" hits differently when rent, housing, and everyday costs take a bigger bite. "Go to college" gets more complicated when the degree comes with a loan balance. "Buy the house" is harder to follow when the price of getting in has moved much faster than the advice.

The advice didn't suddenly become bad. **The world changed faster than the script did.**

That's the advice gap.

Some of the old rules still hold. Some need an update. Others may need to go.

We want to figure out which is which. Instead of arguing about which generation has it right, we test it.

**Household Finance Lab studies that gap empirically.**

---

## What we do

We take publicly available survey microdata, ask questions practitioners actually care about, and publish the cleaning code, the models, the output, and a plain-language write-up we call *Empirically Yours*.

As a mother-daughter research team, we don't have to agree. **The data get a vote.**

---

## New to GitHub? Start here

Most of the people we write for are researchers, not software engineers. You do not need a GitHub account, Git, or a command line to use anything here.

| What you want | What to do |
| --- | --- |
| **Read the findings** | Open any study repo. The front page is the whole write-up. |
| **See the results** | Study repos include tables and figures already generated. Nothing to run. |
| **Read the code** | Click any `.do` or `.py` file. It displays in your browser. |
| **Download everything** | Green **Code** button → **Download ZIP**. |
| **Reproduce a study** | Follow the repo README → Instructions to replicators. You'll need the source data (we say exactly where to get it) and the required software. |
| **Tell us we're wrong** | Open an **Issue** on that repo. Free account, one minute, and it's the entire point of working in public. |

---

## How we work

*We turn mother-daughter disagreements into testable questions.*

1. Pre-specify when we can.
2. Validate before modeling.
3. Keep the receipts.
4. Separate inference from prediction.
5. Teach something reusable.

---

## Empirically Yours

It's the readable version of each study: **what, why, how, and so what.**

Technical enough to learn from, clear enough to read without a journal subscription.

Read them:

- [No. 1: Two Ways to Get a Zero](https://github.com/household-finance-lab/project-01/blob/main/docs/empirically-yours-01-two-ways-to-get-a-zero.md)
- [No. 2: The Five-Point Difference](https://github.com/household-finance-lab/project-02/blob/main/docs/empirically-yours-02-the-five-point-difference.md)
- [No. 3: Cash in Hand, Debt on the Card](https://github.com/household-finance-lab/project-03/blob/main/docs/empirically-yours-03.md)
- [No. 4: Same Money, Different Feelings](https://github.com/household-finance-lab/project-04/blob/main/docs/empirically-yours.md)

And if the result surprises us? **That part stays in.**

---

## Research status

**Research published through Household Finance Lab should not be assumed to have undergone peer review unless explicitly identified as peer reviewed.**

Our GitHub projects are independent research outputs. We publish methods and code so that the work can be scrutinized, reproduced, criticized, and improved.

We also report what we asked, not only what produced statistically significant results.

Null findings, partial support, unexpected results, sensitivity to specification, and limitations of the data are part of the research record.

When a project develops into peer-reviewed scholarship, we will link the publication and clearly distinguish the peer-reviewed article from the open research materials.

---

## Why open research?

Reproducibility makes empirical claims easier to evaluate.

Publishing code and analytical documentation allows other researchers to inspect how a variable was constructed, determine whether a result depends on a particular specification, reproduce an analysis, identify an error, or extend the work in a direction we did not consider.

It also creates opportunities for methodological learning.

For that reason, Household Finance Lab treats code, analytical decisions, validation, null findings, and limitations as research outputs rather than material that disappears after the final table is produced.

---

## Reproducibility standards and resources

We didn't invent the conventions used here.

Household Finance Lab draws on practices developed by researchers, data editors, and organizations working to improve computational reproducibility in the social sciences.

Resources that have informed our approach include:

- **[Social Science Data Editors — template_README](https://github.com/social-science-data-editors/template_README)**
  Guidance for documenting data provenance, availability, computational requirements, and replication instructions.
- **[Review of Financial Studies — template-stata](https://github.com/review-of-financial-studies/template-stata)**
  A reproducible Stata project structure emphasizing relative paths, documented dependencies, and portable execution.
- **[AEA Data Editor — replication resources](https://aeadataeditor.github.io/)**
  Practices for computational reproducibility and verification of empirical research.
- **[Anthony Damico — asdfree](https://github.com/ajdamico/asdfree)**
  Open examples for analyzing complex survey microdata and an important methodological reference for survey-data workflows.
- **[World Bank — stata-tables](https://github.com/worldbank/stata-tables)**
  An example of combining technical explanation with reusable Stata workflows.
- **[Gentzkow and Shapiro / GSLab](https://github.com/gslab-econ)**
  Principles for organizing reproducible social-science research pipelines and separating stages of empirical analysis.
- **[Richard Stanton — project_template](https://github.com/rhstanton/project_template)**
  A contemporary example of reproducible multi-language research architecture and research-artifact provenance.

Individual project repositories identify the specific resources, software, packages, and methodological references used in that analysis.

---

## Who we are

### Lena Gan, PhD, CFP®

**Gen X | Reformed Tiger Mom | Household finance researcher**

Twenty-five years in wealth management practice, now spent asking which parts of the advice she gave households should be retained, modified, or replaced.

Lena works at the intersection of financial planning, household finance, decision science, and survey research. Her research examines financial decision-making, judgment under uncertainty, financial capability and wellness, and how households respond when information or resources are limited.

She works primarily with public microdata, statistical inference, and survey-based empirical methods. Her peer-reviewed work has appeared in outlets including the *Journal of Financial Planning*, *Journal of Personal Finance*, *Applied Finance Letters*, *Journal of Family & Consumer Sciences*, and *Journal of Family Theory & Review*.

[ORCID 0009-0008-4032-4460](https://orcid.org/0009-0008-4032-4460)

### Sara Kay, MSc

**Gen Z | Tiger Cub | Site Reliability Engineer**

Data engineering, reproducible pipelines, and the unglamorous work of making sure the number you got yesterday is the same number you get today.

Also the person the advice was being handed *to*, which turns out to be a useful vantage point.

Sara's role in Household Finance Lab focuses particularly on computational reproducibility and predictive analysis: building workflows that can be rerun, checked, and extended rather than producing results that depend on one analyst's machine or sequence of undocumented steps.

Her research has appeared in the *Applied Business and Economics Journal* and the *Journal of Accounting*. She has presented research at the **AI & Tech Conference at the University of Virginia's Darden School of Business**, the **Behavioral Science & Policy Association Conference at Harvard Kennedy School**, and the **American Association of Family and Consumer Sciences Annual Conference**.

[sarakay.me](https://sarakay.me/)

### Two researchers, two generations

We are also mother and daughter.

That means some of the generational questions behind this lab are not abstract. We have experienced from opposite sides what happens when financial, educational, and career advice developed under one set of conditions is handed to someone making decisions under another.

Rather than assume which generation is right, we would rather ask the data.

---

## Selected peer-reviewed research

**During 2025–2026, our peer-reviewed research was coauthored together**, sometimes with additional collaborators. Selected publications include:

Gan, L., Harris, K., & Kay, S. (2026). Closing the advice gap: Technology interactions in the financial capability–wellness relationship. *Journal of Financial Planning, 39*(3), 70–82.

Gan, L., Gillum, N. L., & Kay, S. (2026). The intersectional theory of planned behavior: Transforming financial behavior theory for contemporary families. *Journal of Family Theory & Review*. <https://doi.org/10.1111/jftr.70046>

Gan, L., & Kay, S. (2025). Impacts of financial knowledge and health on household savings behavior: Evidence from the U.S. Survey of Consumer Finances. *Applied Finance Letters, 14*, 58–79. <https://doi.org/10.24135/afl.v14i.962>

Kay, S., & Gan, L. (2025). Multi-criteria client risk assessment in financial services. *Journal of Accounting, 12*(1), 43–54. <https://doi.org/10.5267/j.ac.2025.8.003>

See the complete publication record on [Google Scholar](https://scholar.google.com/citations?user=f7Iula0AAAAJ).

---

## Using our work

Unless otherwise stated in an individual repository:

- **Code:** MIT License
- **Written research and documentation:** CC BY 4.0

You are welcome to use, adapt, extend, and critique the work subject to those licenses and any restrictions imposed by the original data providers.

Individual research repositories may include a `CITATION.cff` file so GitHub can generate citation information directly.

If you find an error, unexpected result, reproducibility problem, or analytical choice you think deserves another look, open an Issue in the relevant repository.

That's one reason the work is here.

**Contact:** <householdfinancelab@gmail.com>
