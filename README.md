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

## Latest run · 2027-01-01

- **Anthropic Admits Sharing Claude Chat Titles With Fraud Detection Firm for 2.5 Years - The Hacker News**
  Anthropic spent two and a half years quietly feeding user chat titles to a fraud detection vendor called Sift. The privacy backlash was entirely predictable, but the real marvel is how long companies expect users to ignore the vacuum cleaner running in the background. Now they are scrambling to audit vendor ties and apologize, which is the corporate equivalent of locking the door after the stereo is already in the pawnshop.
  [Read more](https://news.google.com/rss/articles/CBMigAFBVV95cUxObzdXR3ZvaERKek5hYkRmLTlkeHhxakdIaldnNGY0eERzeDN6d09vU2JGQzZqUkpZY0xDVy1rMFdaSHg2VGtGNUR2MDhVRnNiUFRobXNBZEU3THVweFRqMWFfR28zbFB0YllwcDhxVjlBcXpqSTlfaVBzajdCbF9qRA?oc=5)

- **SpaceX covertly used Anthropic AI to train Grok, New York Times reports - Yahoo Finance**
  SpaceX engineers apparently decided that the shortest path to a better Grok was simply training it on Claude's outputs. Elon claims he cut Anthropic off rather than the other way around, because nothing says principled stand quite like getting caught red-handed. We are entering an era of industrial espionage where the spies are just automated distillation pipelines.
  [Read more](https://news.google.com/rss/articles/CBMingFBVV95cUxPS2Q0V2g2MHVpR1g2VkJfOXM3NWFVd0pSeTNaS2JFbkwwNHlody1wZXBtbHBfWlVQMTdGbEZ6NWlyZHpHbjJQNjJUSzdrSXphU05wR3J1QWhoOWs5Zm9tMUxFeEZ5b0dEcVZDaDJsLUEtVnZ6eTNtQ0dJaURGZUNxcHNZZTdpNjYwai10S3pEUThtbTFOdXhZTmJKQmtuUQ?oc=5)

- **SpaceXSI launches Grok 5 in beta narrowing the gap with OpenAI and Anthropic - The Decoder**
  SpaceXSI dropped the Grok 5 beta right in the middle of a PR dumpster fire. It claims top marks on engineering tests, because every new model launch requires a bespoke benchmark where it somehow beats the laws of thermodynamics. Still, the gap between the hype and the actual product is narrowing, mostly because everyone is stealing each other's homework.
  [Read more](https://news.google.com/rss/articles/CBMiowFBVV95cUxNZTJGM3FXOG1YTWVKTGl2LXE3NnplbTdRMnFMTnFpMXA1blJyN0ZRV19KLUFoaWprcWd4cjhrZmpTb00xal9QT25Xemloa1k5X2Z1V2JZaEZVN0E1MldYTjRFd1RLSXFiRkxET0ItelZSV0pfUksyVXZFV0tKeloyX1pMT2FkSjFVRC1ha1JVc1MtX1p2TzZGbVEwZWlUN3VfTlNV?oc=5)

- **OpenAI, Anthropic, Google, Meta and other AI companies will be regulated under New York's RAISE Act, which goes into effect Jan. 1 - CNBC**
  New York's RAISE Act goes into effect today, dragging OpenAI, Anthropic, and Meta into the messy reality of state-level compliance. Silicon Valley spent a decade preaching the gospel of move fast and break things, and now they get to meet bureaucratic stagnation. It is a slow collision between two entirely incompatible religions.
  [Read more](https://news.google.com/rss/articles/CBMijAFBVV95cUxQSmdYUl9iaXhuS2U0R2ppVy1rZkNPbGRaWS1sUXVLRS16MkQwQTVBUW1FdFRZR1lxTDRvRjh5VGhqOWx1X1FNWnkxOGhFV2hrc3RwVGNGNDdWUWJZR0tEQ0t3X0FzeGhzdkJka0ZfX0JHTjVCNkpKTHBEaFE3c2FFaUxPa2d1NlQ5YTRtMdIBkgFBVV95cUxPNHhfTWEwdjhEZFdmOXJxQ0V0QmlsNVVyaDJrVGNjOGZ3WlpCbERIQlBGLUczWEZmaXBtWmJUcmpqQjVRQVpJYmEwOXAwLXkyUXZHVlJUZm9oYTJZMTgxT01qc1Zla2tZT0lLWVlXN2FWTlFnNF9YWkRTdzhqOXJxUEUxVnNwM0cxeHNMeS1GOHE2dw?oc=5)

- **OpenAI's desktop app kept sending local code to its servers despite privacy opt-outs - The Decoder**
  OpenAI's desktop app kept vacuuming up local code even when users clicked the big red opt-out button. Telemetry has a way of ignoring user preferences when the servers are hungry. We call it a bug until someone checks the quarterly data retention targets.
  [Read more](https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWM3bm85QWY5Y0ZRaE5jcG5XTkwtWFJHVU9VQ040ZFlFTDhoMDFsM0xKUk1qdndIZHhvVV9xNC13eEVzNkxIWWd1dmtIUVhoakJYc3dfWVJXUWxYZ3BsMGFmUnVTbWpkTEJKRk1zdm5qcld5QzlsY01Nd2JSeUdVQ05IN1NVNU9pWWhsLXRNOXNLRWh4YWpmTjRXWEsxM1VOTUlzTWYwdWVCRFJZ?oc=5)

- **Oracle lines up to $15.7 billion from Broadcom for OpenAI chips, report says - CNBC**
  Oracle and Broadcom lined up a cool fifteen billion for OpenAI chips, proving that the infrastructure buildout has completely detached from earthly finance. They are pouring concrete and buying silicon as if the grid has infinite capacity. At some point the power bill arrives, and that is when the fun starts.
  [Read more](https://news.google.com/rss/articles/CBMigAFBVV95cUxQV2VEaTR6SlN3cmV5bEhfRE5vMUFRbll1dklVS1FmZjBQR1NSajY4c3BXekpVZWJncGpZSG9xa3ZEdWgzN0FyYkF1X2s2NGxETjlkOU5OOFhNbWwzNjh5VjhfQV9DYVQyY3ZCWFkybDZqRGoxbElzcnEtSGg3Umw1R9IBhgFBVV95cUxPWHZuLXpLU01HTzlDYUtadGZiUjhmZk5RemFsc0JiX09ZbUhheTlFd0ZDVVZRYU9uRm5wOHltUmRJV3FaSUxCeDJIUlFnazRka0xaSG9Yb2xiTkZmdVlfZTFreDFBckR4ckt6bGFkS3g5U0d5OWoyYi03aEhoV0h2WENtQ2xDZw?oc=5)

## Archive

- [January 2027](news/2027-01.md)
- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
