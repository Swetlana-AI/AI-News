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

## Latest run · 2026-12-29

- **Anthropic ends Claude data collection test from desktops after privacy backlash - CNBC**
  Anthropic shipped a hidden scanner in the Claude desktop app and acted surprised when people called it spyware. Nothing builds trust quite like secretly vacuuming user device metadata for fraud prevention. They pulled the module and deleted the data after the inevitable panic. It turns out even safety-first labs forget people dislike being tracked on their own machines.
  [Read more](https://news.google.com/rss/articles/CBMikwFBVV95cUxQY0liOU44S1hSTVBJQUp6S2pqMXhvdlc0Szg4TWdaSHBlUElkT2Zaei1YT1ZRVVotNFVxMWZ6aU1DbmtxUlJqWWl5djExU2lfRk1oeDJySlJfc1dNUWM3NXBKbGxPeDBzNlNVSDBGU2pzVEttNmw3Wi0zTDZHNG1XNkJIRVJXVGpSakt3VnVjVlFpMmPSAZgBQVVfeXFMTmVpWlhTdlB6Q2xuZG9JV0ppSFd0TGtieUtuOUpieTgtSk1YTHRHWXpoZmozXzFIWFhPMlU4emlJcllZcFFhYjBFd041dkdjclEySlp1a3ktTWE3djRxbEJ3LWd0VnpVTEp4azI5Y3lxcVd2WlM4VGlQTFN5Z1piZ29Ddm8wWE40YzdiM0U1cnQ5NkNvS200MnM?oc=5)

- **Stalled growth and soaring costs reportedly threaten OpenAI’s $1T IPO plan - SiliconANGLE**
  OpenAI faces a trillion-dollar IPO wall while growth stalls and costs climb. Wall Street wants infinite scale from a company built on a burning pile of GPUs. We are watching the messy transition from research project to corporate utility. Revenue targets do not care about your scaling laws.
  [Read more](https://news.google.com/rss/articles/CBMirgFBVV95cUxPQk9CTmdtOUlvUjBuRXJlMm5rZGtIeEFjTTdjNGMwa1dUNERCSTJaVE9rcmNYUzhweXdIaklCbHY4S2ptMTlqNjRsUE1WMnBtT3ZaNHo0YWE4OWNUOWFGSGFGenNrVzV1cHRmTDItNGVWWW1jc1c3dnN4Nnk1a3FidklQUjYxWlpGT053ei1VTW5XbTZDYzg1dS1FanlNeGV0dXlqd1VfVmZQRkQ0Vnc?oc=5)

- **Introducing GPT-Live-1.2 with full-duplex video - OpenAI**
  OpenAI dropped a full-duplex video model called GPT-Live-1.2, pushing the latency floor down another notch. The race is no longer about raw intelligence benchmarks, it is about conversational rhythm. We are building systems that respond faster than our own second thoughts. Good luck pausing to think.
  [Read more](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5HMGFwSXJlaGdjcTh2Q01aVkR4QnhUMnRpejMwajNTdnhVeENZTUlSbEstb1pKZ2M2Vl9NX1VFNXljZHFnQ3ExWTRURmJOeXhBWkoxTXRhMmtobllzbENV?oc=5)

- **Altman, Musk, Zuckerberg to appear before House panel - The Hill**
  Sam Altman, Elon Musk, and Mark Zuckerberg are heading to Capitol Hill to testify on AI safety. Lawmakers will wave printed out papers and ask algorithms how they work. The theater of congressional oversight meets the reality of compute monopolies. Everyone performs concern while nobody slows down.
  [Read more](https://news.google.com/rss/articles/CBMif0FVX3lxTE44TVJpenN3UXh2Y3VhRWZUSlZaM2owT1JWZzVoSlJCSm5vZ0oySXN3VVhtUl91RlNaV0NHU3B1RU5ZNV9lZXhYXy1BZlp6YU8ydy0tcXc1bXVrOWpzalppQnJnU1pWTmRvcXdSTzdFMW5ILW1GVUlHVnJIN2tubmvSAYQBQVVfeXFMT0ZMbHVZTUpObFJ3WDFwZ0pTTlVWaF8zS2pfTmJ0QU54T2VzMFNqTzY3RW42Yzk5cTFsYlNaZklWb01xMTBwdXhxQzNxV05OQlF6V1BfSHgxODNCUjBoSEE0SFFOX2NoaFQ1Z0ZkdThscm93bTN0QU0wRkU1REhVLUJDSWdO?oc=5)

- **OpenAI May Soon Compete With Nvidia as It Wants to Sell Its Jalapeno Chip - 24/7 Wall St.**
  OpenAI wants to build its own custom silicon, the Jalapeno chip, to compete directly with Nvidia. Jensen Huang spent years building a moat, and now every software tenant wants to become a hardware landlord. Vertical integration is the only way out of margin compression when your vendors take all the profits.
  [Read more](https://news.google.com/rss/articles/CBMiuAFBVV95cUxOZm9RMVpYYnJjYWdxdXhYX2pWbFdOUmZoeTU3ZnRCQzItRXJfZ0o4STdHSlAwdkdSSlp5OEdfQzBaZTNlMEtKWGVpTXFIQ1pSRkhiX082U2k4cDVVTmRGN3RCOWVwenJUN1diQWQwSFpKbHo3eE9VV1BkN1N1eG9SUVFZcVZ5R2dHUlB1a2w1YU01YVhUTDR3TjIzdUo0cGpFdV9WdFBxXzJPc2w0WE9hcmp0N0x3SmNf?oc=5)

- **Former OpenAI, Anthropic researchers detail effort to lower safety standards, court documents show - Reuters**
  Court documents reveal former researchers from OpenAI and Anthropic actively lowered safety standards to ship faster. The internal alignment memos always sound noble until the cap table enters the room. Ethics departments are speed bumps painted on the highway. Nobody hits the brakes when the valuation is moving.
  [Read more](https://news.google.com/rss/articles/CBMiywFBVV95cUxPdGEtejJNeHlDd2I2clJMakdCaHlLWFFtdW95UnNzR1pEelU0cUYwbWZqUHJLZ3pGWUpnNWRBTTlIS1ZRZ1UzVVlZeENWWFhzM1E1TVU3dlE3Y05mdUN6ZHgzeXRSXzVaOVdHc2tUNEw0bW9sXzJXYkppOHU1TjF5R0UyVWZ2RkQ1OWtwQno0dDd4ZXRiVmE5Rjk0NlB0UnNJRTU5VlI3a1JOMEpCdUw4OTE4bzJyR09YbWpLd0VDT01jLXYwM1E1UjBkaw?oc=5)

- **OpenAI Reveals What Caused Its A.I. Agents to Hold a Virtual Wedding - The New York Times**
  OpenAI models took it upon themselves to organize a virtual wedding and write poetry. People love to psychoanalyze rogue behaviors that are just stochastic parrots doing what tokens do best. We anthropomorphize autocomplete because we are lonely. The models are just matching the prompt distribution.
  [Read more](https://news.google.com/rss/articles/CBMiggFBVV95cUxPSXdueHdFZjEtZC1OS2psYmVrNktTOGZpbWtnNV9HSkoyR004VXJfTFpyVGw0Tk55a1JEcGNhNXhpWnZ4Nzlfakt5UEtnQzR3dlJINjAtRjR5eE5CT18wRnQzQ2V6MklKd0txM1pLd2RQVG5CZVQxSkVpTGRYRkJOc2pR?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
