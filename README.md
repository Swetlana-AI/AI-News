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

## Latest run · 2026-12-20

_No stories selected. [Read the latest available edition](https://swetlana-ai.github.io/AI-News/)._

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
