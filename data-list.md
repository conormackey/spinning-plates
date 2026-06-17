# 1. Academic papers and science-of-science

Use these sources for papers, authors, institutions, citations, field evolution, collaboration networks, and science-of-science questions.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [OpenAlex](https://openalex.org) | https://openalex.org | [docs](https://docs.openalex.org) | papers, authors, institutions, concepts, citations, topics, venues, funders |
| [Crossref](https://www.crossref.org) | https://www.crossref.org | [docs](https://api.crossref.org) | DOI metadata, publishers, journal records, funder metadata, references |
| [Semantic Scholar API](https://www.semanticscholar.org/product/api) | https://www.semanticscholar.org/product/api |  | paper search, citation graphs, recommendations, influential citations |
| [PubMed](https://pubmed.ncbi.nlm.nih.gov) | https://pubmed.ncbi.nlm.nih.gov | [docs](https://www.ncbi.nlm.nih.gov/books/NBK25501/) | biomedical and life-science literature |
| [NIH iCite](https://icite.od.nih.gov) | https://icite.od.nih.gov |  | NIH-linked bibliometrics and citation-impact measures |
| [Papers with Code](https://paperswithcode.com) | https://paperswithcode.com |  | AI papers, code links, datasets, tasks, methods, and benchmarks |

## Useful agent tasks

- Pull papers on a topic from 2000 onward and chart growth by year, field, institution, and country.
- Build coauthor networks for a research area.
- Find top papers, authors, venues, institutions, concepts, and funders for a topic.
- Compare topic growth before and after a shock such as ChatGPT.
- Create a literature-review table with abstracts, citations, concepts, venues, and code links.

## Caveats

- Affiliations, author disambiguation, references, and abstracts require validation.
- Coverage varies by field, language, publisher, and year.
- Publication metadata is excellent for exploration, but publication-quality analysis still needs cleaning and checks.

---

# 2. Patents, invention, and technology trajectories

Use these sources for invention, assignees, inventors, technology classes, citations, claims, and regional technology clusters.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [USPTO Open Data Portal](https://data.uspto.gov) | https://data.uspto.gov |  | official USPTO open-data access |
| [PatentsView transition guide](https://data.uspto.gov/support/transition-guide/patentsview) | https://data.uspto.gov/support/transition-guide/patentsview |  | patent data access through the USPTO Open Data Portal |
| [Google Patents Public Datasets](https://console.cloud.google.com/marketplace/product/google_patents_public_datasets/google-patents-public-data) | https://console.cloud.google.com/marketplace/product/google_patents_public_datasets/google-patents-public-data |  | large-scale patent querying in BigQuery |
| [Harvard USPTO Patent Dataset](https://arxiv.org/abs/2207.04043) | https://arxiv.org/abs/2207.04043 |  | NLP-ready patent application text and metadata |

## Useful agent tasks

- Pull patents related to AI, robotics, climate tech, biotech, semiconductors, or another target technology.
- Track patenting by firm, university, inventor, region, or CPC class.
- Match assignees to SEC firms, OpenCorporates records, or grant recipients.
- Build inventor collaboration networks.
- Classify patent abstracts or claims by topic.

## Caveats

- Assignee names are messy and usually need entity resolution.
- Patent counts are not direct measures of innovation quality.
- Patent text is specialized and can be easy to misinterpret without domain knowledge.

---

# 3. Grants and research funding

Use these sources to study research inputs before publications or patents appear.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [NIH RePORTER](https://reporter.nih.gov) | https://reporter.nih.gov | [docs](https://api.reporter.nih.gov) | NIH and related biomedical grants, abstracts, PIs, institutions, funding amounts |
| [NSF Award Search](https://www.nsf.gov/awardsearch) | https://www.nsf.gov/awardsearch | [docs](https://www.research.gov/common/webapi/awardapisearch-v1.htm) | NSF awards, abstracts, PIs, institutions, directorates, programs |
| [Grants.gov](https://www.grants.gov) | https://www.grants.gov |  | grant opportunities, eligibility, programs, and agency solicitations |
| [CORDIS](https://cordis.europa.eu) | https://cordis.europa.eu |  | European Union research projects and Horizon funding |

## Useful agent tasks

- Pull all grants related to a disease, method, technology, or topic.
- Classify grant abstracts into topics.
- Track funding over time by agency, institution, PI, or field.
- Build PI and institutional collaboration networks.
- Match grants to later papers, patents, clinical trials, or firm outcomes.

## Caveats

- Grant records often include intentions, not realized outputs.
- Matching grants to papers or patents requires careful linking.
- Funding amounts and project periods need consistent treatment.

---

# 4. Government contracts, procurement, and public demand

Use these sources to study public-sector demand for emerging capabilities before markets are fully legible.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [USAspending.gov](https://www.usaspending.gov) | https://www.usaspending.gov | [docs](https://api.usaspending.gov) | federal contracts, grants, loans, recipients, agencies, award amounts |
| [SAM.gov Contract Opportunities](https://sam.gov/opportunities) | https://sam.gov/opportunities | [docs](https://open.gsa.gov/api/get-opportunities-public-api/) | pre-solicitations, solicitations, award notices, sole-source notices |
| [FPDS](https://www.fpds.gov) | https://www.fpds.gov |  | federal procurement records and contract-action details |
| [Massachusetts COMMBUYS](https://www.commbuys.com) | https://www.commbuys.com |  | Massachusetts state procurement |
| [New York City PASSPort](https://www.nyc.gov/site/mocs/passport/about-passport.page) | https://www.nyc.gov/site/mocs/passport/about-passport.page |  | New York City procurement |
| [California FI$Cal](https://fiscal.ca.gov) | https://fiscal.ca.gov |  | California public finance and procurement context |

## Useful agent tasks

- Find all AI-related federal contracts since 2018 and group them by agency, vendor, NAICS, PSC, and amount.
- Monitor new solicitations around a technology or policy area.
- Compare agency demand language before awards are made.
- Track small-business vs. large-firm participation.
- Build a dashboard of public-sector demand by topic and agency.

## Caveats

- Award descriptions can be vague and classification codes can be noisy.
- Opportunity notices and award records often need to be linked manually.
- Vendor names require entity resolution.

---

# 5. Firms, filings, and public-company text

Use these sources for firm strategy, disclosures, financials, risk factors, AI adoption, R&D, and market reactions.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [SEC EDGAR](https://www.sec.gov/edgar) | https://www.sec.gov/edgar | [docs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | 10-Ks, 10-Qs, 8-Ks, XBRL facts, risk factors, business descriptions |
| [SEC Company Facts API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | https://www.sec.gov/search-filings/edgar-application-programming-interfaces |  | structured XBRL company facts |
| [Yahoo Finance](https://finance.yahoo.com) | https://finance.yahoo.com |  | quick exploratory price and market data |
| [yfinance](https://github.com/ranaroussi/yfinance) | https://github.com/ranaroussi/yfinance |  | unofficial Python access to Yahoo Finance data |
| [Alpha Vantage](https://www.alphavantage.co) | https://www.alphavantage.co |  | documented APIs for stocks, FX, crypto, commodities, technical indicators, and news/sentiment |
| [Nasdaq Data Link](https://data.nasdaq.com) | https://data.nasdaq.com | [docs](https://docs.data.nasdaq.com) | financial, economic, alternative, and institutional data products |

## Useful agent tasks

- Download 10-K risk factors for a set of firms and classify changes over time.
- Track mentions of AI, automation, agents, supply chain, China, remote work, or climate.
- Extract business descriptions and compare them to GICS or NAICS classifications.
- Build firm-year text measures and join them to financial facts.
- Prototype market-event dashboards around announcements.

## Caveats

- SEC access requires respecting fair-access rules and rate limits.
- yfinance is unofficial and best for exploration, not final publication pipelines.
- Text sections vary across firms and years.

---

# 6. Macroeconomic, regional, labor, and demographic controls

Use these sources for empirical controls and context variables.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [FRED](https://fred.stlouisfed.org) | https://fred.stlouisfed.org | [docs](https://fred.stlouisfed.org/docs/api/fred/) | macroeconomic and financial time series |
| [BEA](https://www.bea.gov) | https://www.bea.gov | [docs](https://apps.bea.gov/API/signup/) | GDP, income, trade, industry accounts, regional accounts |
| [BLS](https://www.bls.gov) | https://www.bls.gov | [docs](https://www.bls.gov/developers/) | employment, wages, occupations, inflation, productivity, job openings |
| [U.S. Census APIs](https://www.census.gov/data/developers/data-sets.html) | https://www.census.gov/data/developers/data-sets.html |  | population, demographics, geography, business patterns, income, housing |
| [County Business Patterns](https://www.census.gov/programs-surveys/cbp.html) | https://www.census.gov/programs-surveys/cbp.html |  | establishments, employment, and payroll by county and industry |
| [ZIP Code Business Patterns](https://www.census.gov/programs-surveys/cbp.html) | https://www.census.gov/programs-surveys/cbp.html |  | establishments, employment, and payroll at ZIP-code level |

## Useful agent tasks

- Build county-year controls for employment, payroll, population, education, income, and industry mix.
- Pull macro indicators and align them to firm-quarter or firm-year data.
- Add regional economic conditions to grants, contracts, patents, or publication data.
- Create maps and time-series charts for project context.

## Caveats

- Geographic units change over time.
- Time frequency and release lags differ across sources.
- Industry and occupation code changes need crosswalks.

---

# 7. Companies, organizations, nonprofits, and entity matching

Use these sources to resolve messy organization names and link entities across datasets.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [OpenCorporates](https://opencorporates.com) | https://opencorporates.com | [docs](https://api.opencorporates.com) | company lookup, corporate registries, global company identifiers |
| [GLEIF LEI Data](https://www.gleif.org/en/lei-data/gleif-api) | https://www.gleif.org/en/lei-data/gleif-api |  | Legal Entity Identifiers, standardized entity data, parent relationships |
| [IRS Tax Exempt Organization Search Bulk Data](https://www.irs.gov/charities-non-profits/tax-exempt-organization-search-bulk-data-downloads) | https://www.irs.gov/charities-non-profits/tax-exempt-organization-search-bulk-data-downloads |  | nonprofits, foundations, universities, associations, Form 990 data |
| [Open990](https://www.open990.org) | https://www.open990.org |  | nonprofit search and Form 990 exploration |
| [Wikidata](https://www.wikidata.org) | https://www.wikidata.org | [docs](https://query.wikidata.org) | entity IDs, crosswalks, people, organizations, places, external identifiers |

## Useful agent tasks

- Resolve messy company names to stable IDs.
- Match vendors from procurement data to corporate entities.
- Build nonprofit and foundation datasets.
- Create crosswalks between SEC CIKs, LEIs, OpenCorporates IDs, Wikidata IDs, and websites.

## Caveats

- Entity matching is often probabilistic and needs human review.
- Subsidiaries, parent companies, aliases, and mergers complicate analysis.
- Open datasets can be incomplete or stale.

---

# 8. Labor, talent, skills, and human capital

Use these sources for workforce, skills, occupations, labor demand, immigration, and technical talent questions.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [O*NET](https://www.onetonline.org) | https://www.onetonline.org | [docs](https://www.onetcenter.org/database.html) | occupations, skills, tasks, abilities, work activities, knowledge areas |
| [OFLC Disclosure Data](https://www.dol.gov/agencies/eta/foreign-labor/performance) | https://www.dol.gov/agencies/eta/foreign-labor/performance |  | H-1B, H-2A, H-2B, PERM, prevailing wage, employer/job-title demand |
| [BLS Occupational Employment and Wage Statistics](https://www.bls.gov/oes/) | https://www.bls.gov/oes/ |  | occupational employment and wages by geography and industry |
| [Lightcast](https://lightcast.io) | https://lightcast.io |  | job postings and skills data, usually commercial access |
| [GitHub](https://github.com) | https://github.com |  | public repositories, developers, organizations, issues, PRs |
| [GH Archive](https://www.gharchive.org) | https://www.gharchive.org |  | hourly public GitHub activity archives and BigQuery dataset |

## Useful agent tasks

- Track employer demand for AI/ML talent through job titles and wage data.
- Map AI exposure by occupation using tasks and skills.
- Compare developer-tool adoption through GitHub repositories, stars, forks, issues, and PRs.
- Study how occupational skill requirements change over time.

## Caveats

- Job-posting data is often commercial and can have sampling biases.
- GitHub users are not representative of all software workers.
- Occupational mappings require careful crosswalks.

---

# 9. Digital behavior, open web, and AI adoption

Use these sources for web change, public attention, platform diffusion, agent/crawler behavior, and ephemeral data.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [Common Crawl](https://commoncrawl.org) | https://commoncrawl.org |  | large-scale web snapshots, domains, pages, HTML, text, links |
| [Internet Archive / Wayback Machine](https://archive.org/web/) | https://archive.org/web/ | [docs](https://archive.org/help/wayback_api.php) | historical web pages and disappeared content |
| [GDELT](https://www.gdeltproject.org) | https://www.gdeltproject.org |  | global news, media attention, events, themes, organizations, locations |
| [Wikimedia Pageviews API](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/) | https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/ |  | Wikipedia and Wikimedia pageviews, edits, public attention |
| [Google Trends](https://trends.google.com) | https://trends.google.com |  | search interest over time and geography |
| [BuiltWith](https://builtwith.com) | https://builtwith.com |  | website technology stacks |
| [Wappalyzer](https://www.wappalyzer.com) | https://www.wappalyzer.com |  | technology lookup from websites |

## Useful agent tasks

- Scan top domains for llms.txt, robots.txt, AI crawler rules, sitemaps, pricing pages, and AI policy pages.
- Use Wayback to track when firms added AI features or changed terms of service.
- Track public attention to technologies through Wikipedia pageviews, Google Trends, and GDELT.
- Analyze technology adoption across websites.
- Build domain-level datasets from web snapshots.

## Caveats

- Scraping requires legal, ethical, and technical care.
- Large web datasets usually need cloud processing or sampling.
- Public attention proxies can be noisy and platform-dependent.

---

# 10. AI ecosystem, models, datasets, and benchmarks

Use these sources to study AI as an innovation ecosystem.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [Hugging Face Hub](https://huggingface.co) | https://huggingface.co | [docs](https://huggingface.co/datasets) | models, datasets, model cards, dataset cards, tasks, downloads, likes |
| [Papers with Code](https://paperswithcode.com) | https://paperswithcode.com |  | AI tasks, benchmarks, code links, datasets, leaderboards |
| [Artificial Analysis](https://artificialanalysis.ai) | https://artificialanalysis.ai |  | model pricing, latency, speed, quality comparisons |
| [LMArena](https://lmarena.ai) | https://lmarena.ai |  | human preference model comparisons |
| [OpenRouter](https://openrouter.ai) | https://openrouter.ai |  | model routing, pricing comparison, API access to many models |
| [Epoch AI](https://epoch.ai) | https://epoch.ai |  | AI trends, compute estimates, model capabilities, cost trends |

## Useful agent tasks

- Track model releases in a field.
- Compare open vs. closed model capabilities and costs.
- Analyze dataset growth by task, language, license, and organization.
- Study benchmark saturation and leaderboard movement.
- Build a model-routing comparison for a project.

## Caveats

- Model benchmarks can be gamed or become stale.
- Prices and performance change quickly.
- Downloads, likes, and stars are imperfect adoption measures.

---

# 11. Geography, local markets, and physical infrastructure

Use these sources to connect innovation to place, infrastructure, and regional ecosystems.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [OpenStreetMap](https://www.openstreetmap.org) | https://www.openstreetmap.org | [docs](https://wiki.openstreetmap.org/wiki/Overpass_API) | local infrastructure, amenities, roads, transit, schools, hospitals, labs, businesses |
| [Geocodio](https://www.geocod.io) | https://www.geocod.io |  | geocoding, Census tract matching, congressional districts |
| [TIGER/Line Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) | https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html |  | U.S. geographic boundaries and roads |
| [Data Center Dynamics](https://www.datacenterdynamics.com) | https://www.datacenterdynamics.com |  | data-center industry news and infrastructure tracking |

## Useful agent tasks

- Map universities, labs, hospitals, accelerators, coworking spaces, and infrastructure in a region.
- Match organizations to Census tracts, counties, states, or congressional districts.
- Build local innovation-cluster datasets.
- Track AI data-center buildouts and energy infrastructure announcements.

## Caveats

- Geocoding and address matching need validation.
- OSM coverage varies by region.
- Infrastructure news needs careful source verification.

---

# 12. International comparisons

Use these sources for country-year or region-year comparative projects.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [World Bank Data](https://data.worldbank.org) | https://data.worldbank.org | [docs](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation) | country-year indicators, GDP, education, health, trade, governance, infrastructure |
| [OECD Data Explorer](https://data-explorer.oecd.org) | https://data-explorer.oecd.org | [docs](https://www.oecd.org/en/data/insights/data-explainers/2024/09/api.html) | OECD statistics, innovation, education, labor, productivity, trade, science and technology |
| [Eurostat](https://ec.europa.eu/eurostat) | https://ec.europa.eu/eurostat | [docs](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-introduction) | European statistical data, NUTS regions, industries, labor, economy, population |
| [Our World in Data](https://ourworldindata.org) | https://ourworldindata.org | [docs](https://github.com/owid) | clean global datasets on development, health, energy, population, technology, climate |

## Useful agent tasks

- Build country-year controls for science-output regressions.
- Compare AI policy, R&D spending, GDP, education, patenting, and publications across countries.
- Add international context to innovation projects.
- Create cross-country plots for presentations.

## Caveats

- Country definitions and series coverage vary.
- International comparisons require harmonized measures.
- Missingness can be non-random across countries and years.

---

# 13. Policy, law, and regulation

Use these sources to study policy change, legal text, regulation, comments, and institutional constraints.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [Federal Register](https://www.federalregister.gov) | https://www.federalregister.gov | [docs](https://www.federalregister.gov/developers/documentation/api/v1) | U.S. federal rules, notices, proposed rules, executive orders |
| [Regulations.gov](https://www.regulations.gov) | https://www.regulations.gov | [docs](https://open.gsa.gov/api/regulationsgov/) | public comments, dockets, and rulemaking participation |
| [Congress.gov](https://www.congress.gov) | https://www.congress.gov | [docs](https://api.congress.gov) | U.S. bills, amendments, sponsors, committees, legislative text |
| [CourtListener](https://www.courtlistener.com) | https://www.courtlistener.com | [docs](https://www.courtlistener.com/help/api/) | U.S. legal opinions, courts, dockets, judges |

## Useful agent tasks

- Track AI-related regulation and legislative proposals.
- Analyze public comments on AI, labor, health, finance, or climate rules.
- Compare proposed vs. final rule language.
- Build legal-event datasets around technology disputes.

## Caveats

- Legal data requires careful interpretation.
- Public comments can include duplicates or campaigns.
- Policy timing needs precise dating.

---

# 14. Surveys, public opinion, and social attitudes

Use these sources to connect innovation to beliefs, behavior, trust, and social change.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [General Social Survey](https://gss.norc.org) | https://gss.norc.org |  | long-running U.S. social attitudes |
| [American National Election Studies](https://electionstudies.org) | https://electionstudies.org |  | political behavior, attitudes, voting, institutions |
| [Pew Research Center Datasets](https://www.pewresearch.org/download-datasets/) | https://www.pewresearch.org/download-datasets/ |  | public opinion surveys on technology, media, internet, politics, and social trends |
| [IPUMS](https://www.ipums.org) | https://www.ipums.org |  | harmonized census and survey microdata |

## Useful agent tasks

- Find survey measures related to technology, work, institutions, trust, science, and social change.
- Build descriptive plots of public attitudes over time.
- Compare demographic groups.
- Add public-opinion context to policy or technology adoption projects.

## Caveats

- Survey weights, question wording, and sampling frames matter.
- Some datasets require registration or restricted-use agreements.
- Comparing survey questions over time requires caution.

---

# 15. Social platforms and online communities

Use these sources for early signals, product feedback, technical communities, and qualitative exploration.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [Reddit API](https://www.reddit.com/dev/api/) | https://www.reddit.com/dev/api/ |  | public community discussion |
| [Stack Exchange Data Explorer](https://data.stackexchange.com) | https://data.stackexchange.com |  | programming Q&A and technical knowledge |
| [Hacker News API](https://github.com/HackerNews/API) | https://github.com/HackerNews/API |  | technology community posts and comments |

## Useful agent tasks

- Track discussion around new tools or technologies.
- Analyze complaints, feature requests, adoption narratives, or failure modes.
- Study diffusion of developer practices through Q&A.
- Create qualitative corpora for exploratory coding.

## Caveats

- Respect platform terms, privacy expectations, and IRB/ethics considerations.
- Online communities are not representative samples.
- Deleted content and user privacy require care.

---

# 16. Climate, energy, and infrastructure

Use these sources for AI infrastructure, chips, data centers, industrial policy, energy, and environmental questions.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [U.S. Energy Information Administration](https://www.eia.gov) | https://www.eia.gov | [docs](https://www.eia.gov/opendata/) | energy production, consumption, prices, electricity, fuel, generation |
| [EPA Greenhouse Gas Reporting Program](https://www.epa.gov/ghgreporting) | https://www.epa.gov/ghgreporting | [docs](https://www.epa.gov/ghgreporting/ghgrp-reported-data) | facility-level greenhouse gas emissions |
| [NREL Data Catalog](https://data.nrel.gov) | https://data.nrel.gov |  | renewable energy, buildings, transportation, grid, solar, wind |

## Useful agent tasks

- Track electricity prices and demand across regions.
- Compare regions for data-center siting.
- Match facilities to firms and regions.
- Study clean-energy technology adoption.
- Add energy context to AI infrastructure research.

## Caveats

- Facility matching can be hard.
- Energy units and geographic definitions need standardization.
- Infrastructure data often requires combining official and news sources.

---

# 17. Health, clinical, and biomedical data

Use these sources for biomedical innovation, clinical research, health systems, and medical-AI projects.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [ClinicalTrials.gov](https://clinicaltrials.gov) | https://clinicaltrials.gov | [docs](https://clinicaltrials.gov/data-api/about-api) | clinical trials, interventions, sponsors, conditions, locations, phases, outcomes |
| [openFDA](https://open.fda.gov) | https://open.fda.gov |  | drug labels, adverse events, recalls, device events, enforcement reports |
| [CMS Data](https://data.cms.gov) | https://data.cms.gov |  | Medicare, Medicaid, providers, hospitals, public quality measures |

## Useful agent tasks

- Track trial activity in a disease area.
- Compare industry vs. university trial sponsorship.
- Study AI-related clinical trials.
- Match trials to publications, patents, and grants.
- Build regional health-system datasets.

## Caveats

- Clinical data requires domain knowledge.
- Trial registrations are not the same as completed results.
- Health data can raise privacy and ethics concerns even when public.

---

# 18. Education and universities

Use these sources to study universities, programs, students, research institutions, and education markets.

## Sources

| Name | Link | Docs/API | Best for |
|---|---|---|---|
| [IPEDS](https://nces.ed.gov/ipeds/) | https://nces.ed.gov/ipeds/ |  | U.S. higher-education institutions, enrollment, finances, completions, staff, tuition |
| [College Scorecard](https://collegescorecard.ed.gov/data/) | https://collegescorecard.ed.gov/data/ |  | colleges, costs, outcomes, earnings, admissions, programs |
| [Carnegie Classification](https://carnegieclassifications.acenet.edu) | https://carnegieclassifications.acenet.edu |  | classification of U.S. higher-education institutions |

## Useful agent tasks

- Build university-level panels.
- Study degree production by field.
- Compare institutional types.
- Add higher-education controls to science and innovation projects.

## Caveats

- Institution IDs and classifications need crosswalks.
- Program definitions can change over time.
- Outcomes data can be lagged and incomplete.

---

# Quick index by research question

| Research question | Start here |
|---|---|
| What papers exist on this topic? | OpenAlex, Semantic Scholar, Crossref |
| Who funds this research? | NIH RePORTER, NSF Awards, Grants.gov |
| What inventions exist? | USPTO, PatentsView, Google Patents |
| Which firms are involved? | SEC EDGAR, OpenCorporates, GLEIF |
| What is government buying? | SAM.gov, USAspending, FPDS |
| What changed on the web? | Wayback Machine, Common Crawl |
| What is public attention doing? | GDELT, Wikimedia Pageviews, Google Trends |
| What are developers adopting? | GitHub, GH Archive, Papers with Code |
| What are AI people building? | Hugging Face, Papers with Code, OpenRouter |
| What local context matters? | Census, BLS, BEA, OpenStreetMap |
| What macro controls are needed? | FRED, BEA, BLS, World Bank, OECD |
| What policy changed? | Federal Register, Regulations.gov, Congress.gov |
| What nonprofits/foundations matter? | IRS 990s, Open990, OpenCorporates |
| What universities are involved? | IPEDS, College Scorecard, OpenAlex |
| What clinical activity exists? | ClinicalTrials.gov, openFDA, PubMed |
