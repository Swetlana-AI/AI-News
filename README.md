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

## Latest run · 2026-12-17

- **US states sue OpenAI, Anthropic and Google to stop 'ultrahazardous' AI - BBC**
  Four US states are suing to halt frontier model development, treating codebases like hazardous waste. It is a wonderfully theatrical gesture that ignores how software actually moves across borders. The attorneys general are trying to regulate physics with an injunction.
  [Read more](https://news.google.com/rss/articles/CBMiW0FVX3lxTE82RUtkY1ZiYkc1aUhsXzJJSWJnTEtmWm9yYXhjdUlRV0U3ZUZjVHQ0MWpNekstT1JfcXZYcllXQktwamg4X3BaVk51bGlONU1qSU56S3RES2pvNjA?oc=5)

- **Anthropic in talks for $17 billion financing to buy Nvidia chips, source says - Reuters**
  Anthropic is lining up seventeen billion dollars for silicon while everyone else argues about safety guidelines. The real infrastructure race isn't about data centers anymore. It is about who can lock down the supply chain before the money printer runs dry.
  [Read more](https://news.google.com/rss/articles/CBMi0gFBVV95cUxPY1VaeFg4RjUwaDBiQ3I1TTl2VGFXNzh0enBhbk03Vm1EUEFIcXkxazE5aG5xNnN2VmkxY19mOGh6MHVJdjU1T08wckpVek1sQ3ZHb1pWUG0xdDZPYTFMMWMyNU90MldvTHZsMFJ2b2k2VTQwc3pELUh5M3VyQTh4TWE2V2FMSjQ3a2RCYjRxTVR5UzZwU1lHYkJTNnFzNGxrTUR2SDBkTXZkekJoYnJ4MjF5aDZRUmJBaklWa2FZTnRFRjJrcHg4a3NGZS1FdDJrN1E?oc=5)

- **OpenAI Executives Discussed Springtime IPO - The Information**
  OpenAI is reportedly eyeing a springtime IPO while facing resistance from banks on credit lines. The narrative of infinite private capital is bumping into public market accounting rules. Turns out you actually have to show a path to profitability when the adults are holding the ledger.
  [Read more](https://news.google.com/rss/articles/CBMiigFBVV95cUxPR0gxekF1OXMta3c5Q1lBa2tyQmNEaF95aWQ1ZXowSC1yWHloQW9xSk1UamN2YkxkUUtzQjRRS2RfcEVGWlpwdldlTlhhQXVkaGctUU9OODBQbFNKSm9leXh0VG44Y0NRc3B4TmRKZHQza2F4YUZpQ3VGeVVGMktPSTczaDZZRGxleUE?oc=5)

- **OpenAI says AI model has proved decades-old math conjecture carrying $1 million prize - Anadolu Ajansı**
  OpenAI claims a model solved a decades-old math conjecture worth a million dollars, sparking an immediate turf war over proofs. We are outsourcing our abstract thought to large matrices while mathematicians squabble over who gets credit for the prompt. A very human ending to a machine breakthrough.
  [Read more](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNWHRnV3czWGl1eTQ4WTRLWktYaFdqZmJRdm9jemVsLW5EZlFCQ1VGNHFmTmxMc1hkbU5YOHVEazZYb08xbVRCQUxLRnlXb2E2MWFqb3pDbHZuRlNJY3dZNnlYeEctQlZrMVhGX2F5NjdybnZRSTlmRXY4bDdQX1FOMS1OdnRsYlRmNEp1Z1oxV3VERS1KN1lLSHlhc1BrS0duVE96dUVkdnlWRTUzdXp3d0NNZWh0d3Jpd01lbU03T0xHUlluVlhUejREOWVIeEZIWEE?oc=5)

- **OpenAI’s Skydive offers high-speed voice-controlled computer use - TechCrunch**
  The new Skydive tool lets users control computers entirely through voice. We spent forty years building graphical interfaces to get away from typing, and now we are talking to our machines like a 1980s sci-fi captain. Progress is just looping back to where it started with better latency.
  [Read more](https://news.google.com/rss/articles/CBMinwFBVV95cUxPekV1LUdwTjgxWDdWUllhVGlQM1NZODliZE1heEw3RlFLakxPeUFuaTUyeUlaS2hIb2FiZ1VlN0xKQVJhT3NHakd4UDJxZnhFYkhSRDVrcHVQLVNOQ2tjbnNIYS1DSENtSHl5SzE1M2l2ZTZhVXYzcEVTZktvdE41OVRvNUdhVWpySVZHTTRubnRCaWpaeXlXWU41ckZva2c?oc=5)

- **Anthropic CEO Dario Amodei warns rogue AI could take over the internet as early as 2027 - Axios**
  Dario Amodei is warning that rogue AI could take over the internet by next year while simultaneously raising billions for more compute. There is a strange theater in chief executives funding the apocalypse while asking for regulatory moats to keep competitors out. Nothing protects a monopoly quite like a good existential panic.
  [Read more](https://news.google.com/rss/articles/CBMie0FVX3lxTE5SelBLa21PTXhsdHN3SUROTkFWY3QtTW5sQkp6cEs2RnRmREk0ZDJLRTI1ZU95WXM5NUVfbVBfVVhBbXRtM211MER0S1RLbG9LY3lQLXQwYnhCaGhyeWU4VHA5cUNucFBSYUNvMGNXdmNPcHJfa1B6RzJlTQ?oc=5)

- **Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive - TechCrunch**
  Former safety researchers are stepping forward to claim both labs bent their own protocols to stay competitive. Corporate governance always bends when the venture capital starts pooling at the door. Ethics are great until someone mentions market share.
  [Read more](https://news.google.com/rss/articles/CBMixAFBVV95cUxPb3BwTW9WMmNRR0d5ZkJyb1o2LTlUTzJTMUlVODdkbnJDRG1VS29FY0RmOFhQZG5rT2FPa2U3YVRWc0NMTGZPWEpBTHUyRDRpSE42NXJKUFJhdUpNeEgxOVU4S2VNcFlMa09URFBsMkRFUnJGZjhXaEo2cG84c2lnOG11cXF1R2ZfamE4SU1zQ0FYLWs2d3FXR25fSVBiZWN6b0x5eUdEdTl3MGx2QWJyTWVFNGdRRlNiUWllMDIzTXAwNUdV?oc=5)

- **OpenAI, Anthropic and Meta Disrupt Russian AI-Powered Military Recruitment Operation Targeting 20 Countries - Homeland Security Today**
  Anthropic, OpenAI, and Meta apparently teamed up to disrupt a Russian military recruitment operation. Big tech companies are now acting as geopolitical private security firms while pretending to just build productivity software. The lines between software vendors and nation-states dissolved quietly over coffee.
  [Read more](https://news.google.com/rss/articles/CBMiggJBVV95cUxNa2Q3bjVKOW5UYlJYdTFEMlBTT0V3azdYMFRQM1NCYUh4UEVyc1N2c0l2VExMcjRsa2xudjcyMWlicTdLTDhtX3VhZ2FrV2tNdDVRSnpGNlJzMW5QMjlhc1hGeC1ONFJGM1l4Q2hpVGFra1dVTkNXWlhPX09DVUYtYTc2cFY3cUlXOTVWMndEQmZab1NuSGJPWHZ5TDUxTC1RSTkzbjMzS0k0cGZteHZmT1NUX2YwUHk5T0hvbGJhNjNVVkx3OExFRENvZ1FERHFTLW9TYzBUemJjeGtGRzJhWXBEcEQzWGhJSlBycDJrVEZkNlNORU9ENGZ1Rkh4WjNoc0E?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
