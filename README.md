<h1 align="center">Zaher Karp, M.P.H.</h1>

<p align="center">
  <!-- title:start -->
  <strong>Manager, Data Science and Engineering</strong> · Baltimore Health Analytics
  <!-- title:end -->
  <br>
  Production analytics in regulated healthcare: CMS Star Ratings, HEDIS, and value-based care.
</p>

<p align="center">
  <a href="https://www.zaherkarp.com"><img alt="Website" src="https://img.shields.io/badge/Website-1D6835?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://linkedin.com/in/zkarp"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square"></a>
  <a href="https://scholar.google.com/citations?user=exrRbXMAAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
  <a href="https://public.tableau.com/app/profile/zaher.karp/vizzes"><img alt="Tableau Public" src="https://img.shields.io/badge/Tableau_Public-E97627?style=flat-square"></a>
  <a href="https://www.zaherkarp.com/blog/"><img alt="Writing" src="https://img.shields.io/badge/Writing-1D6835?style=flat-square&logo=rss&logoColor=white"></a>
  <a href="https://www.zaherkarp.com/resume.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-1D6835?style=flat-square"></a>
  <a href="mailto:me@zaherkarp.com"><img alt="Email" src="https://img.shields.io/badge/Email-1D6835?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

## About

I build and govern production analytics systems in regulated healthcare: pipelines, semantic layers, and CMS Star Ratings quality-measure systems that clinical, operational, and executive teams can trust and act on.

I started as a news writer and book editor, moved into healthcare research at UW-Madison, and now lead data engineering. That path still shapes how I work: clear questions, defensible methods, and results that change decisions. Today I'm a player-coach manager, building and running the pipelines while managing the engineers who own them.

## What I work on

- **Production data pipelines** — EHR data modeling across Epic, Cerner, Veradigm, and athenahealth; ETL/ELT on AWS and Databricks; stored procedures built to survive edge cases in regulated populations
- **Analytics governance** — semantic layers, metric definitions, and dbt-versioned models that give stakeholders one version of truth
- **Value-based care analytics** — ACO, MSSP, HEDIS, and CMS Medicare Stars performance tracking; benchmarking and significance testing against CMS methodology
- **Platform reliability** — observability, incident response, and cost optimization across cloud data infrastructure

## Featured projects

<!-- projects:start -->
- **Medicare Advantage Insight Engine** — A self-running feed that scores healthcare news for Medicare Advantage relevance with an explainable, deterministic model and publishes what clears the threshold as a feed and daily briefing.  
  [Daily Briefing](https://signal.zaherkarp.com/briefing.html) · [Live feed](https://signal.zaherkarp.com/) · [Methodology post](https://www.zaherkarp.com/blog/medicare-advantage-insight-engine/) · [Source](https://github.com/zaherkarp/medicare-advantage-insight-engine)
- **ECDS Shock Index** — A framework that scores how exposed each Medicare Advantage Stars measure is to the move from claims-based HEDIS reporting to ECDS, and rolls measure scores up to a contract-level risk tier. Runs on illustrative inputs.  
  [Methodology post](https://www.zaherkarp.com/blog/ecds-shock-index/) · [Source](https://github.com/zaherkarp/ecds-shock-index)
- **Healthcare Workforce Transition Platform** — An O*NET-based model estimating reskilling transition probabilities across the healthcare workforce, sorting targets into Ready Now, Trainable, and Long-Term Reskill with a skill-domain gap analysis.  
  [GitHub](https://github.com/zaherkarp/skillsprout) · [Post](https://www.zaherkarp.com/blog/onet-reskilling-probabilities/)
- **Stars Cliff Simulator** — An interactive teaching demo of the 4.0 star Quality Bonus Payment cliff in CMS Star Ratings, fit on CMS contract-level data. Vanilla JS, no dependencies.  
  [Live demo](https://www.zaherkarp.com/star-rating-predictor/) · [Post](https://www.zaherkarp.com/blog/star-rating-predictor-methodology/)
- **Care Delivery Workflow Changes** — An interrupted time series evaluation of a care-delivery redesign, separating the level shift at implementation from the underlying trend.  
  [Case study](https://www.zaherkarp.com/case-study-care-redesign/) · [Post](https://www.zaherkarp.com/blog/interrupted-time-series-care-redesign/)
- **Practice Automation Analytics, healthfinch Charlie** — A return-on-investment model for clinical practice automation, built on Epic Clarity extracts and delivered as a stakeholder-facing dashboard.  
  [Post](https://www.zaherkarp.com/blog/practice-automation-workflow-roi/)
- **Paper Saver** — Why one training run's compute bill misleads an annual model budget: an XGBoost cost estimator, the yearly costs it leaves out, and a comparison of AWS, Azure and GCP by operational maturity.  
  [GitHub](https://github.com/zaherkarp/paper-saver) · [Post](https://www.zaherkarp.com/blog/paper-saver-estimating-xgboost-compute-costs-on-aws/) · [Follow-up](https://www.zaherkarp.com/blog/paper-saver-cloud-maturity-and-lock-in/)
<!-- projects:end -->

## Selected impact

- **Baltimore Health Analytics** — Manage two data scientists (a lead and an IC); own measure methodology, pipeline reliability, and release governance for a Medicare Advantage Stars analytics platform. Built a self-service forecast-versus-actual Stars cutpoint dashboard adopted by data science and the CEO.
- **Health Catalyst** — Led the post-acquisition migration of all analytics to a multi-cloud (AWS + Azure/Databricks) stack. Cut monthly storage cost ~50% and weekly load latency by 24+ hours; standardized SQL into reusable stored procedures (~70% codebase reduction).
- **healthfinch** — First analytics hire. Built a HIPAA- and HITRUST-compliant platform from scratch unifying app data and four EHR systems; authored Epic Clarity report libraries deployed across 50+ health systems; governed dashboards absorbed 7× user growth and saved 400+ prep hours per quarter.

## Writing

Long-form essays on healthcare data engineering, Stars methodology, and measurement. A few recent ones:

<!-- writing:start -->
- [I called it a null result. The Bayes factor says two to one.](https://www.zaherkarp.com/blog/null-result-two-to-one/)
- [My tags know the topic. They cannot see the argument.](https://www.zaherkarp.com/blog/tags-know-the-topic-not-the-argument/)
- [Three Datomic patterns for Medicare Stars data](https://www.zaherkarp.com/blog/datomic-patterns-medicare-stars/)
- [The watermark only moves after the save](https://www.zaherkarp.com/blog/watermark-only-moves-after-the-save/)
- [Operational measures were the ballast in Star Ratings. CMS just removed them.](https://www.zaherkarp.com/blog/stars-final-rule-operational-ballast/)
<!-- writing:end -->

Full archive at [zaherkarp.com/blog](https://www.zaherkarp.com/blog/).

## Research

Peer-reviewed work on accountable care (Medicare Shared Savings), clinic design and team efficiency, and EHR optimization in primary care, from my years at UW-Madison.

<!-- research:start -->
6 peer-reviewed publications ([Google Scholar](https://scholar.google.com/citations?user=exrRbXMAAAAJ), [ResearchGate](https://www.researchgate.net/profile/Zaher-Karp)). The two most cited:

- [Approaches and challenges to optimizing primary care teams' electronic health record usage](https://pubmed.ncbi.nlm.nih.gov/25584902/) — *Journal of Innovation in Health Informatics* (2014)
- [Influence of environmental design on team interactions across 3 family medicine clinics](https://pubmed.ncbi.nlm.nih.gov/30913920/) — *Health Environments Research & Design Journal* (2019)
<!-- research:end -->

## Tech stack

<!-- stack:start -->
**Engineering & data**  
![SQL](https://img.shields.io/badge/SQL-2F4F63?style=flat-square) ![Python](https://img.shields.io/badge/Python-2F4F63?style=flat-square&logo=python&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-2F4F63?style=flat-square) ![DuckDB](https://img.shields.io/badge/DuckDB-2F4F63?style=flat-square) ![Parquet](https://img.shields.io/badge/Parquet-2F4F63?style=flat-square) ![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-2F4F63?style=flat-square&logo=rubyonrails&logoColor=white) ![Clojure](https://img.shields.io/badge/Clojure-2F4F63?style=flat-square&logo=clojure&logoColor=white) ![Perl](https://img.shields.io/badge/Perl-2F4F63?style=flat-square&logo=perl&logoColor=white) ![SAS](https://img.shields.io/badge/SAS-2F4F63?style=flat-square) ![Stata](https://img.shields.io/badge/Stata-2F4F63?style=flat-square) ![R](https://img.shields.io/badge/R-2F4F63?style=flat-square&logo=r&logoColor=white) ![git](https://img.shields.io/badge/git-2F4F63?style=flat-square&logo=git&logoColor=white)

**Cloud & BI**  
![AWS](https://img.shields.io/badge/AWS-3B3B3B?style=flat-square) ![Azure](https://img.shields.io/badge/Azure-3B3B3B?style=flat-square) ![Databricks](https://img.shields.io/badge/Databricks-3B3B3B?style=flat-square&logo=databricks&logoColor=white) ![Okta](https://img.shields.io/badge/Okta-3B3B3B?style=flat-square&logo=okta&logoColor=white) ![Sisense](https://img.shields.io/badge/Sisense-3B3B3B?style=flat-square) ![Periscope](https://img.shields.io/badge/Periscope-3B3B3B?style=flat-square) ![Power BI](https://img.shields.io/badge/Power_BI-3B3B3B?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-3B3B3B?style=flat-square&logo=grafana&logoColor=white) ![Datadog](https://img.shields.io/badge/Datadog-3B3B3B?style=flat-square&logo=datadog&logoColor=white)

**Healthcare**  
![HEDIS](https://img.shields.io/badge/HEDIS-5E5E5E?style=flat-square) ![CMS Medicare Stars](https://img.shields.io/badge/CMS_Medicare_Stars-5E5E5E?style=flat-square) ![ACO](https://img.shields.io/badge/ACO-5E5E5E?style=flat-square) ![MSSP](https://img.shields.io/badge/MSSP-5E5E5E?style=flat-square) ![HIPAA](https://img.shields.io/badge/HIPAA-5E5E5E?style=flat-square) ![HITRUST](https://img.shields.io/badge/HITRUST-5E5E5E?style=flat-square) ![ICD-10](https://img.shields.io/badge/ICD--10-5E5E5E?style=flat-square) ![RxNorm](https://img.shields.io/badge/RxNorm-5E5E5E?style=flat-square) ![HL7](https://img.shields.io/badge/HL7-5E5E5E?style=flat-square) ![Epic](https://img.shields.io/badge/Epic-5E5E5E?style=flat-square) ![Cerner](https://img.shields.io/badge/Cerner-5E5E5E?style=flat-square) ![Veradigm](https://img.shields.io/badge/Veradigm-5E5E5E?style=flat-square) ![athenahealth](https://img.shields.io/badge/athenahealth-5E5E5E?style=flat-square)
<!-- stack:end -->

## Education

**M.P.H., Biostatistics** (2015) and **B.A., English Literature** (2007), University of Wisconsin-Madison. Graduate Certificate in Patient Safety / Human Factors Engineering (2015).

---

<p align="center"><sub>Title, stack, writing, projects, and research above are generated from <a href="https://www.zaherkarp.com">zaherkarp.com</a>'s sources of truth (see the <a href="https://www.zaherkarp.com/colophon/">colophon</a>). · Madison, WI · Remote</sub></p>
