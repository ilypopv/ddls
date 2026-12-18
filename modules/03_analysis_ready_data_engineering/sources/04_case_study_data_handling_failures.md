# Lesson 3 sources 04: published data-handling failure accounts (case study candidates)

Collected: 2026-10-16. Every URL below was opened and returned readable content. The planned case study (many-to-many join between lab results and visits duplicating subjects) has NO verified published account; the items here are the closest verified accounts of silent, structural data-handling failures with concrete numbers. The lesson must present its join scenario as synthetic/illustrative, using these only as real-world analogues.

- **URL:** https://www.itnews.com.au/news/file-format-fail-behind-englands-covid-case-underreporting-554318
- **Type:** news report
- **Summary:** 15,841 COVID-19 cases went unreported between 25 September and 2 October 2020. Laboratories sent CSVs that were loaded into legacy .xls templates (65,536-row limit versus 1,048,576 for .xlsx); each template could hold about 1,400 cases before further records were silently ignored. Discovered the following week; fix was to split files.
- **Use in lesson:** Case study analogue: silent truncation with no row-count reconciliation. A schema/row-count check (rows in = rows out) would catch it. Mapping to the join scenario is by analogy.

- **URL:** https://blogs.city.ac.uk/cityshortcourses/2020/10/13/what-really-caused-the-excel-error-in-nhs-test-and-trace-covid-19-system-an-in-depth-technical-analysis/
- **Type:** university technical analysis (blog)
- **Summary:** Over 15,000 positive cases missed 25 September to 2 October 2020; found 5 October 2020; "Pillar 2" commercial-lab data; automated CSV-to-Excel import via VBA truncated beyond about 65,000 rows; root cause attributed to user-level (ignored warning) or developer-level (inadequate error handling) failure. Figures differ slightly from iTnews (15,841 exact vs "over 15,000"), so cite as approximate.
- **Use in lesson:** Second account of the same incident for cross-checking numbers.

- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC8357140/
- **Type:** peer-reviewed article ("Gene name errors: Lessons not learned")
- **Summary:** Scanned 166,139 genomics articles in PubMed Central (2014-2020); 11,117 had supplementary Excel gene lists; 3,436 (about 30.9%) contained gene name errors, versus 19.6% in an earlier 2016 study; errors continued unabated after the 2016 report; 15.7% of errors were five-digit internal date formats.
- **Use in lesson:** Evidence that unvalidated type coercion in spreadsheets corrupts identifiers at scale; motivates explicit string dtypes, schema validation and controlled terminology. Counts from the fetched summary; verify against the article before quoting.

- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11626570/
- **Type:** peer-reviewed article ("The epidemiology of errors in data capture, management, and analysis")
- **Summary:** Examined 786 retracted clinical-research articles (2011-2020). Among 884 retraction notices, 42% described problems generating or acquiring data and 28% involved preparing or analyzing data; 95% of de novo data-collection articles (580 of 608) did not describe data capture and storage methods; only 5% shared data and 1% mentioned reproducibility tools or code sharing.
- **Use in lesson:** Base-rate evidence for why validation and provenance matter in clinical research data.

## Topic map

| Plan topic / step | Sources |
| --- | --- |
| Case study (silent data loss/corruption, concrete counts) | itnews; City blog; PMC8357140; PMC11626570 |
| Missing/incorrect value encoding, controlled terminology | PMC8357140 |
| Provenance and documentation of data handling | PMC11626570 |

## Gaps

- No verified published case of a many-to-many join silently duplicating subject records between a lab-results table and a visit table. A Retraction Watch headline mentioning a "data merge error in depression paper" appeared only as a sidebar snippet in search results and could not be opened or confirmed; excluded.
- The original 2016 gene-name study (Ziemann et al., Genome Biology 17:177, doi:10.1186/s13059-016-1044-7) could not be opened (redirect to authentication); it is cited only via the 2021 follow-up above.
- BBC and Guardian articles on the Excel incident could not be fetched (tool blocked); not listed.
