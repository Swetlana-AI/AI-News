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

## Latest run · 2026-12-28

- **Anthropic disables hidden Claude Desktop device-inspection test following 'spyware' accusations — 'Umber Finch' component could tally keypresses, check open ports, and scan hardware to detect misuse - Tom's Hardware**
  Anthropic gets caught running a secret device-inspection module called Umber Finch in the Claude Desktop app to hunt down commercial resellers. People call it spyware because, well, it catalogs open ports and keypresses without telling anyone. Turns out even safety-first labs get twitchy when revenue targets start looking fictional.
  [Read more](https://news.google.com/rss/articles/CBMi8wJBVV95cUxQQkF0V1ZxTFJFZjVTVUx4LTJhRmItWVdrZ3BmRERvajViV1JCeHBRR1hNZGhlQjQ5VUpheE8zZjVlNVh0VW82OGh4aXBaQmRZT2tDaFJRRTVoVUYxb0w0TjVZVExBaUItUUEwbXVGdFYzc2tRWm9hMkI2eW9PZVQ2cGhldU5JMlM1VWxJWUUwdDN4SE1OOFN3T3JCZEJ0ZzhDemx0YkVraWZkSzdwcjlOR1FVNjJxeS1ndVhYS2RtVUVxRlpWejZZSElUVXh6anpvV1lpU0c3QW5IN212OS1ZNzNOU3VxMnZtRXRnMmtBWDRDMl9meFNuZE0xeDJMQ0dyMzkzSnZ3N0xlb1F2WEcxekwyTXBEOVc5cWxneWRxYnJJUGFRZk95dDYyUGdyenVSSGN1RVB3T0MteDNlVDBNYUxrYUN6MlRLN1FPZ3I3SjdBRXY0amZ4dUpObC1WZl9PZWdjREhTNV9IalUzS1BCYXZPdw?oc=5)

- **CRWV, NBIS, ORCL: OpenAI Suppliers Plunge Premarket As AI Lab Reportedly Misses Internal Q4 Target - Yahoo Finance**
  OpenAI reportedly misses its internal fourth-quarter targets while burning billions in cash, dragging hardware suppliers down with it. Wall Street is finally realizing that a trillion-dollar valuation needs more than vibes and expensive compute. Not that anyone will stop spending, of course.
  [Read more](https://news.google.com/rss/articles/CBMinAFBVV95cUxQMVlGQkVSTlF6b2RJNU9jdm5ESm5wdm4yN2pBMTc1aTFvSU03T25QeHlocVlkcFMtOFp1R0Z3Tkx4bTV4dFlVSlNvQUJwYy14ZmkzbHdyOWRZaTF6MERKWmNWcDBmNDV2S3FpbmxVV3gzQm5OSUtsT3pHbmh0ZE12ZDRkU0d1U19HeUxXVFZuNjBaZ0pnNUlpTEpLbEM?oc=5)

- **Former OpenAI, Anthropic researchers detail effort to lower safety standards, court documents show - Reuters**
  Court documents reveal that former researchers from both OpenAI and Anthropic actively lowered safety standards to ship faster. Everyone loves a good manifesto about existential risk until the quarterly milestones show up. The gap between the PR blog and the git commit log remains undefeated.
  [Read more](https://news.google.com/rss/articles/CBMiywFBVV95cUxPdGEtejJNeHlDd2I2clJMakdCaHlLWFFtdW95UnNzR1pEelU0cUYwbWZqUHJLZ3pGWUpnNWRBTTlIS1ZRZ1UzVVlZeENWWFhzM1E1TVU3dlE3Y05mdUN6ZHgzeXRSXzVaOVdHc2tUNEw0bW9sXzJXYkppOHU1TjF5R0UyVWZ2RkQ1OWtwQno0dDd4ZXRiVmE5Rjk0NlB0UnNJRTU5VlI3a1JOMEpCdUw4OTE4bzJyR09YbWpLd0VDT01jLXYwM1E1UjBkaw?oc=5)

- **OpenAI says its AI proved the full Birch and Swinnerton-Dyer formula—but mathematicians have not validated the claim - Latin Times**
  OpenAI claims its AI proved the Birch and Swinnerton-Dyer formula, but actual mathematicians refuse to validate it. We have officially entered the era of academic LARPing where the model says it solved the millennium prize problem and the marketing department prints the t-shirts. Peer review is just an inconvenience when you have an IPO to feed.
  [Read more](https://news.google.com/rss/articles/CBMihwFBVV95cUxQUWJDWUFsd0R0NXJoWG9JckUxOC0wWUhOSnpQeEVwSEJNVUo3MU1ZRU9SZW5SR2l0YTUwMk9tR2N3aDZ0aTRONmdMLURDU0FHbFRrVkJwYXJNUEphMlVXTUZpbzVDRmpLSjBVU0lvOUNCWDc3MGhCQzRQNDI1UDF4a0p4eTVXeEU?oc=5)

- **Sam Altman Is Adding Prepper Amenities to His House. Should We Be Worried? - The New York Times**
  Sam Altman builds prepper amenities into his house while selling the public on an AI utopia. The cognitive dissonance of building the apocalypse machine while stocking canned beans in the basement is almost charming. At least he is honest about the survival odds.
  [Read more](https://news.google.com/rss/articles/CBMilgFBVV95cUxNVFF3OUdrZG5CV3VIdmMzWjZKVmtkNDB2NjBwb2ZrQl9Cc3M4Y1hMUC1HeVQwdkNKSXQwY0dqT2lWcXcwQmNZNHpPOVRlMFlublRqMkZxVHFYT3RIZWtJZ3UxeXZOLWVTSWFGUUU5SVdzQW9mMy1uNjVDeXRvLXZkME4yNGljd20yYlMwT1pNMzBEaVNST3c?oc=5)

- **Harvard Researcher Says Anthropic's AI-Generated Biological Hypotheses Contain "Obvious Biological and Chemical Constraints That Claude Has Overlooked" - Futurism**
  A Harvard researcher points out that Anthropic's hyped biological hypotheses contain basic chemical errors that Claude completely overlooked. We are trusting models to cure diseases while they occasionally forget high school chemistry. But hey, the investor deck looks great.
  [Read more](https://news.google.com/rss/articles/CBMiogFBVV95cUxPWGRCR0xyNUswLV9TWVpXVHhqdFpSSEpLdUFvTDlBM2p4NEFKeXQ3US12cS0tLVhVR25jWV9VVlRKUXFpWkFRNmlsSnFVQm1XTWs3cm4xTzRTRndkWUd1cmdJcDU2VFJDMzFtT01EUUZPTGxLS1JHX0JqZXFtVVFDRUhvR2lBWmRUMjVHQnZBZUZBVGgwLUhsREptV3FBQ1lQV3c?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
