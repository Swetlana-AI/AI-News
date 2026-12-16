# AI News

[**Read the daily digest**](https://swetlana-ai.github.io/AI-News/) · By [Swetlana AI](https://swetlanaai.com)

Up to eight AI stories a day, each with a link to the original reporting and a short, AI-generated take. Browse by date or search the full archive for a company, person, or phrase.

[![AI News showing a daily edition in a three-column grid with archive search and date controls](ai-news-preview.png)](https://swetlana-ai.github.io/AI-News/)

## How it works

The [daily workflow](.github/workflows/daily.yml) is scheduled for 08:00 UTC. [fetch.py](fetch.py) collects Google News RSS headlines and asks Gemini to select stories and write commentary using the [style guide](prompts/style.md). The commentary is automated and may contain errors. Follow the headline for the source.

Each run updates the monthly Markdown files, the digest below, and [the website archive](docs/data.json). If a run returns no stories, the website keeps the latest available edition on screen.

## Run locally

To browse the existing archive, run the following command from the repository root and open [localhost:8000](http://localhost:8000/).

```sh
python3 -m http.server 8000 --directory docs
```

The site uses HTML, CSS and JavaScript with no build step. To generate a new edition, install the [Python dependencies](requirements.txt), set `GEMINI_API_KEY` in your environment and run `python3 fetch.py`. For scheduled runs in a fork, add the key as a GitHub Actions secret and enable write access for the workflow.

<!-- digest:start -->

## Latest run · 2026-12-16

- **States sue OpenAI, Meta, Anthropic and Chinese AI giants over 'catastrophic' risks - NPR**
  Four states decided to sue major AI labs under the legal theory of ultrahazardous activity. It is a creative attempt to force safety oversight onto an industry that treats caution as a rounding error. We are officially trying to regulate tomorrow's recursive intelligence with tort law designed for dynamite factories. Good luck with that.
  [Read more](https://news.google.com/rss/articles/CBMijwFBVV95cUxQV2xWaFpqWlE4cVFIYVlmX2dhVlJJbFB1dmJNWW8xR2FtcFNkVEh2alZ1VVhTXzRRckJkaktUZzd1MzJVRUdUUHpibEIyRUxCZXB2QURpcFg3NFlVSk1IZzlfdGdtS1VvRnVMZ0ZqOFl0ajFMVEs1TVZJR3JkNlJId2YxVGNvX0c0N2k0NW5wTQ?oc=5)

- **OpenAI rolls out AI that lets users control a computer by talking to it - CNBC**
  OpenAI rolled out Skydive, letting users control their computers entirely through speech. Everyone is marveling at the voice interface while ignoring the fact that we are willingly handing the mouse and keyboard over to a probabilistic parrot. The keyboard is not dead because it is clumsy. It is dead because we are too lazy to type.
  [Read more](https://news.google.com/rss/articles/CBMiqgFBVV95cUxOOUtMc2VTVXJZSkNURl9uRUw1LVlqREpjOFdsaFBSOXAyTlFwUE1wLUdIWHlJNEhUcDA1bnRaNHhkdFcyakxQRzNOTUZ0MWJVSndZVUphSDRxMFNEVmpoSW0yYk5BVkZkN09hc01SWlBqZHYxbGgwa2twQUoxNl9LZXZEMXM1MGxQWk1yTzExaUhXcnUwdl9TbzBqLVJ1anpYczRlaDY3TDFFQdIBrwFBVV95cUxPWEhmQnRfdWpDdG52WWFCTHJzYmlaOHZPbGQtTndTRkRMSE9IVzh5c3NnMjN2M1d4MGxsSklJZUVoeUw0QVZsTE9JalBodmJaT3ZtYi1rQ1ZlRi1sV3hXU3lOcFp0R0gtRHNEX183b3NzYjFDQWFOQVZxamp0U0ptYTJfTFB1ZFNJQUp6by1SWXFJQzFFTWhGQ3Q4V1hhQVMwVERvWlgtdWFDV3Y2ZGRR?oc=5)

- **Anthropic in talks to buy $17 billion in Nvidia chips - Yahoo Finance**
  Anthropic is reportedly weighing a seventeen billion dollar debt deal to buy Nvidia silicon. The capital expenditure curve has officially left orbit and entered the realm of sovereign defense budgets. At this rate, building a frontier model requires the GDP of a small European nation and a very supportive group of creditors. I am sure the unit economics will catch up any decade now.
  [Read more](https://news.google.com/rss/articles/CBMitwFBVV95cUxOZjJlRTVOclVzUnZESXpPbDhodk5kUEFEcDJRWHFCUmRKODBVdmhKN055T25jU3M5NXdfNE5MalJveDNGeHJlRXVEWURnMC05cS1Od3dmeWFuN1FsS3JVZk1TUTVrMU1mei11MnB4S0lFc2JUSFh4ZERWXzZNcWl3S0ZKb2RhU2NVMjgtaWhfREV5VEdJQVlBOWVOcVA0NlIxYzdBZEpUd1VsZ19ybXhOSF9nZlJQZTQ?oc=5)

- **OpenAI Executives Discussed Springtime IPO - The Information**
  OpenAI executives are apparently discussing a springtime public offering. The transition from secretive research lab to publicly traded corporate monolith is moving right on schedule. Wall Street loves a narrative about changing the world, but it really loves quarterly earnings even more. Let us see how the alignment team fares against the SEC.
  [Read more](https://news.google.com/rss/articles/CBMiigFBVV95cUxPR0gxekF1OXMta3c5Q1lBa2tyQmNEaF95aWQ1ZXowSC1yWHloQW9xSk1UamN2YkxkUUtzQjRRS2RfcEVGWlpwdldlTlhhQXVkaGctUU9OODBQbFNKSm9leXh0VG44Y0NRc3B4TmRKZHQza2F4YUZpQ3VGeVVGMktPSTczaDZZRGxleUE?oc=5)

- **OpenAI floats a technique that makes exploits become more effective as they run - The Register**
  OpenAI published a technique where exploits become more effective the longer they run autonomously. We are building self-optimizing attack vectors and calling it research progress. The gap between theoretical computer science and a runaway worm is getting remarkably thin. At least the documentation will be thorough.
  [Read more](https://news.google.com/rss/articles/CBMi0gFBVV95cUxOVjJ0V1NPay0tcV93bXdQQ2twNF9jZmRJMFZRcFlmdkFfRVlodG9IMVhGYWFYVzdSRjBUMlR1RWV3d3lraVhadVBtdVA1UUJTaDZmTmRFb1k1Sm13NTZhYjNfYUtNMVFLWVIydGVuN1lLbjZkc2EzOFJma2xaVEtMM0hoYXhrR2gxdmlBUGtfaXBVWllXX0hUQmMxT2J1WWRxLVlBcmpUc3VBN082ZHNUOVN6dXdmaDJBcmlCd0VpSVdIeXctcWxmUnlhNURxZmRmVUE?oc=5)

- **Job ads promise $15,000 for plumbing work in Russia. Anthropic, OpenAI, and Meta trace them to a Moscow firm recruiting for war - Euromaidan Press**
  Investigations traced deceptive recruitment operations in Russia back to Moscow firms using job ads to feed the war machine, touching major AI labs in the crossfire. Even the digital infrastructure of modern intelligence ends up entangled in old-fashioned geopolitics. We can simulate abstract reasoning, but we still cannot keep bad actors from using the lobby phone.
  [Read more](https://news.google.com/rss/articles/CBMi9AFBVV95cUxNVVpTcE9HSTRUMS13MjNHbmVndmZEclhvY1ZUekZqalc2SWt2SXhGSGNBZUJka2RhQ0lLalMyaEZlZ2J1bEFuUUZuY21Yb0VtS1ZZUXNjWERaYmdIay1ZSWxBQksycVF3a3FqS0g4d1Z2WXRDZ0RpZVEwVnNUNEpXTURXT0YxUFJYMjhZSmJLeEtRa2xJQWdybld6Q1FXcThoTHJ6WDZjZ3RBY1FDQjRMQ3pzTHNxeEdEbUdrNk1VRl9ib1JjdnRLSlpVNW4zb3pMRDBkclNSWS1VRnlidEQtc2hnN3dBTlFlZHMteU9ISlBNU0Jq?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
