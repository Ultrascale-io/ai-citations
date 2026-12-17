# What AI chatbots cite: 29,931 sources from ChatGPT, Claude, Gemini and Perplexity (December 2026)

A dataset by [Ultrascale.io](https://ultrascale.io), an AI marketing service that asks AI engines buyers' questions every week and records every page each answer cites. Compiled by Igor Krasnik, founder of Ultrascale.io. The live version is recounted every Monday at **https://ultrascale.io/ai-citations**.

![What AI cites when buyers pick a company: company pages 38%, lists 28%, articles 23%, Reddit 1%](images/page-types.png)

## Key findings

- **Company pages are the most-cited type: 38%** of the 29,931 sources (11,422), cited in 62% of answers
- **Lists and comparisons are 28%** ("best of", alternatives, "X vs Y"), cited in 49% of answers. **Articles and guides are 23%**
- **Reddit is 1.0%** (286 sources), though it is the single most-cited site. ChatGPT 0.3%, Claude 0%, Gemini 3.4%, Perplexity 0.3%
- **The 10 most-cited sites are 4.0%** of all sources (1,200). The other 96% is a long tail of company sites, niche blogs and lists
- **The engines differ:** company pages are 53% of ChatGPT's sources, lists are 37% of Claude's, Gemini cites nothing in 28% of its answers, and Perplexity cites 10.0 sources per answer

## Files

| File | What's in it |
| --- | --- |
| [page-types.csv](page-types.csv) | Share of sources and of answers, by type of page, all 4 engines |
| [engines.csv](engines.csv) | Share of sources by page type for each engine, sources per answer, answers citing nothing |
| [top-sites.csv](top-sites.csv) | The 10 most-cited sites |

## Sources by page type

| Page type | Share of sources | Sources | Answers citing it |
| --- | --- | --- | --- |
| Company pages | 38% | 11,422 | 62% |
| Lists and comparisons | 28% | 8,519 | 49% |
| Articles and guides | 23% | 6,814 | 50% |
| Directories and stores | 3.3% | 993 | 11% |
| Government and research | 2.7% | 820 | 9.3% |
| Docs and help pages | 1.5% | 458 | 5.9% |
| Forums and social | 1.2% | 366 | 6.2% |
| Reddit | 1.0% | 286 | 4.8% |
| Videos | 0.8% | 253 | 4.3% |

## By engine

| | ChatGPT | Claude | Gemini | Perplexity |
| --- | --- | --- | --- | --- |
| Company pages | **53%** | 34% | 43% | 31% |
| Lists and comparisons | 14% | **37%** | 24% | 32% |
| Articles and guides | 15% | 22% | 20% | 28% |
| Reddit | 0.3% | 0% | **3.4%** | 0.3% |
| Videos | 1.0% | <0.1% | 2.9% | <0.1% |
| Sources per answer | 4.1 | 5.5 | 6.0 | **10.0** |
| Answers citing nothing | 11% | 17% | **28%** | 0% |

![Each AI picks different pages: ChatGPT 53% company pages, Claude 37% lists, Gemini 28% cite nothing, Perplexity 10 sources an answer](images/engines.png)

## Method

- **Questions:** 940 questions buyers ask ("which tool should I use for X", "best agency for Y", "X alternatives") about the markets of 104 companies, most of them small. A company checked every week counts once for each week
- **Engines:** each question asked in ChatGPT, Claude, Gemini and Perplexity through their APIs, with web search on. The consumer apps can answer a little differently
- **Dates:** answers from the weeks of November 16 to December 14, 2026: 4,692 answers, 29,931 cited sources
- **Page types:** sorted by rules, from each page's address and title. Where a page lives decides its type, so a "best tools" thread on Reddit counts as Reddit. A few pages in 100 can land in the wrong type

## How to cite

> Ultrascale.io, "What AI chatbots cite: 29,931 sources from ChatGPT, Claude, Gemini and Perplexity," November 16 to December 14, 2026. https://ultrascale.io/ai-citations

Free to use under CC BY 4.0: link to https://ultrascale.io/ai-citations and give the date you read it.

## About

[Ultrascale.io](https://ultrascale.io) is an AI marketing service for small B2B and SaaS companies: it writes and publishes SEO articles, social posts and short videos, and reports each week on what ChatGPT, Claude, Gemini and Perplexity say about a company. Not related to AMD's UltraScale chips. Write-up of the first 4 weeks: [We counted 26,305 sources AI chatbots cite. Reddit was 1%](https://iamigor.substack.com/p/we-counted-26305-sources-ai-chatbots). Write-up of the 5 weeks to December 14, engine by engine: [What sources does ChatGPT cite? The results from 29,931 sources](https://www.linkedin.com/pulse/what-sources-does-chatgpt-cite-results-from-29931-igor-krasnik-ob1qf/), on LinkedIn.
