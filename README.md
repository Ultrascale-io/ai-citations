# What AI chatbots cite: 26,305 sources from ChatGPT, Claude, Gemini and Perplexity (December 2026)

A dataset by [Ultrascale.io](https://ultrascale.io), an AI marketing service that asks AI engines buyers' questions every week and records every page each answer cites. Compiled by Igor Krasnik, founder of Ultrascale.io. The live version is recounted every Monday at **https://ultrascale.io/ai-citations**.

![What AI cites when buyers pick a company: company pages 38%, lists 28%, articles 23%, Reddit 1%](images/page-types.png)

## Key findings

- **Company pages are the most-cited type: 38%** of the 26,305 sources (10,023), cited in 61% of answers
- **Lists and comparisons are 28%** ("best of", alternatives, "X vs Y"), cited in 49% of answers. **Articles and guides are 23%**
- **Reddit is 1.0%** (257 sources), though it is the single most-cited site. ChatGPT 0.3%, Claude 0%, Gemini 3.4%, Perplexity 0.3%
- **The 10 most-cited sites are 3.9%** of all sources (1,034). The other 96% is a long tail of company sites, niche blogs and lists
- **The engines differ:** company pages are 54% of ChatGPT's sources, lists are 37% of Claude's, Gemini cites nothing in 29% of its answers, and Perplexity cites 10.0 sources per answer

## Files

| File | What's in it |
| --- | --- |
| [page-types.csv](page-types.csv) | Share of sources and of answers, by type of page, all 4 engines |
| [engines.csv](engines.csv) | Share of sources by page type for each engine, sources per answer, answers citing nothing |
| [top-sites.csv](top-sites.csv) | The 10 most-cited sites |

## Sources by page type

| Page type | Share of sources | Sources | Answers citing it |
| --- | --- | --- | --- |
| Company pages | 38% | 10,023 | 61% |
| Lists and comparisons | 28% | 7,446 | 49% |
| Articles and guides | 23% | 6,046 | 49% |
| Directories and stores | 3.4% | 899 | 11% |
| Government and research | 2.8% | 728 | 9.4% |
| Docs and help pages | 1.5% | 386 | 5.6% |
| Forums and social | 1.2% | 309 | 5.9% |
| Reddit | 1.0% | 257 | 4.8% |
| Videos | 0.8% | 211 | 4.1% |

## By engine

| | ChatGPT | Claude | Gemini | Perplexity |
| --- | --- | --- | --- | --- |
| Company pages | **54%** | 34% | 43% | 31% |
| Lists and comparisons | 14% | **37%** | 24% | 32% |
| Articles and guides | 14% | 22% | 20% | 29% |
| Reddit | 0.3% | 0% | **3.4%** | 0.3% |
| Videos | 0.9% | 0% | 2.8% | <0.1% |
| Sources per answer | 4.0 | 5.5 | 5.9 | **10.0** |
| Answers citing nothing | 12% | 18% | **29%** | 0% |

![Each AI picks different pages: ChatGPT 54% company pages, Claude 37% lists, Gemini 29% cite nothing, Perplexity 10 sources an answer](images/engines.png)

## Method

- **Questions:** 875 questions buyers ask ("which tool should I use for X", "best agency for Y", "X alternatives") about the markets of 91 companies, most of them small. A company checked every week counts once for each week
- **Engines:** each question asked in ChatGPT, Claude, Gemini and Perplexity through their APIs, with web search on. The consumer apps can answer a little differently
- **Dates:** answers from the weeks of November 16 to December 7, 2026: 4,132 answers, 26,305 cited sources
- **Page types:** sorted by rules, from each page's address and title. Where a page lives decides its type, so a "best tools" thread on Reddit counts as Reddit. A few pages in 100 can land in the wrong type

## How to cite

> Ultrascale.io, "What AI chatbots cite: 26,305 sources from ChatGPT, Claude, Gemini and Perplexity," November 16 to December 7, 2026. https://ultrascale.io/ai-citations

Free to use under CC BY 4.0: link to https://ultrascale.io/ai-citations and give the date you read it.

## About

[Ultrascale.io](https://ultrascale.io) is an AI marketing service for small B2B and SaaS companies: it writes and publishes SEO articles, social posts and short videos, and reports each week on what ChatGPT, Claude, Gemini and Perplexity say about a company. Not related to AMD's UltraScale chips. Write-up: [We counted 26,305 sources AI chatbots cite. Reddit was 1%](https://iamigor.substack.com/p/we-counted-26305-sources-ai-chatbots).
