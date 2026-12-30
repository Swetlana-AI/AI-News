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

## Latest run · 2026-12-30

- **Anthropic turns off cybersecurity test after AI scanned users’ desktops - The Guardian**
  Anthropic tried to slip device monitoring into a desktop update under the guise of fraud prevention, and users noticed immediately. They call it a test gone wrong. It is actually the inevitable friction between selling moral safety and needing telemetry.
  [Read more](https://news.google.com/rss/articles/CBMiowFBVV95cUxNY0k1SUFYZ1VfYmFJaTB2bW5oWVYzcUZIRzVFcjdxaTZmYU8tLUluckJpQTl2Z0wzUzZib1RJdFprYWI4bms1UEFQak5UQjk0TEVQa3ZqNnFaM0hVZUUzS1BNMkNDSW84eXFWeEZuODdHbjZLaHM2UExrTVVMZW5ZUXhyV2ROeTFiSndsT2RhdUVpY2paS2Y3NkVPRVN0VDJPcmJr?oc=5)

- **Oracle Borrowing Up To $16 Billion to Buy OpenAI’s Jalapeño Chips - The Information**
  Oracle is borrowing billions to buy chips for OpenAI, which sounds like finance and reads like desperation. The infrastructure bill is coming due, and we are funding it with corporate debt gymnastics. Nobody mentions what happens when the queries stop scaling.
  [Read more](https://news.google.com/rss/articles/CBMimgFBVV95cUxQeUdsWUdFS294cnRnYno1UkFrc0xqQTJpbzhNWlRWaUs2bmdiSjhEVDc4QVVNcXFwMGtRVFRPOGEyVFZIRW5mTUVqR0FMWHM0T0c1MFJVcVVzWS1RM1lHaUZpRDRkRzJRa1VfNVBVX2tHMG8yT0lNbmdMeVJPbHJISnFfdmFNVlZoeWQ2WDV6M013b3BhV28wZmVR?oc=5)

- **How Elon Musk Copied Anthropic’s A.I. and Got Caught - The New York Times**
  Elon Musk got caught copying Anthropic models to train Grok, proving that copyright is just a suggestion when you have a cluster to feed. The purity wars of AI labs dissolve the second someone needs a benchmark to beat.
  [Read more](https://news.google.com/rss/articles/CBMikAFBVV95cUxPTHo3ZEZ5dGFTVEI4Vy04RlozYVltcTlqUW9Da0p1TnBpVUw3TldYb3VhTzc0bEdQaWYzNy1CZmNGZHJoczJNclNkbGk5OExScXJTZ0J6LXZlYmVRdGR3SFplOHZaWXZRSy12NTVLdDBTWl8xbU4zb2t0YVh5ajctS3NwejRoSDhFa3RPT1Q2blM?oc=5)

- **Anthropic's A.I. Found 270 Potential Biological 'Discoveries.' Now, the Company Will Pay Scientists Up to $100 Million to Test Them - Smithsonian Magazine**
  Anthropic's model found hundreds of biological discoveries and now they are paying scientists to test them. We have finally automated the brainstorming phase of science, leaving humans to do the manual labor of checking if the machine hallucinated a cure for death.
  [Read more](https://news.google.com/rss/articles/CBMihwJBVV95cUxOQ2wwWlc0T2dhemYzUXctdUlURS0tcVRvMG16c0o5TkhHTzM2ckJjaDFJeVdIZ19ieHpTX1ZXTC1VYTdtZWxQc25BTTdoUlI4Nlp2alJRZlJzM2pob0ZRYjFqb1JQaUllcW1sSW5lSnUzRnc2TXBvQkxMZ3poNG81am45MnV4dUV3Nm01UkRsVXVxLUUtd1YwSnNoVWRaYU40UVZHWkctSTFxMG9sUHVCeloyZ0gxSE5MLTNNeUdPc28yZ3BDbjV3ampTWi1HRUR5M2NzRkhtZTF1OWNpRXhjLVgwcnhzc2FJY2RSaGt0bVQ1NTh6MFUyMTM0WVA3RXlGWjRIYnliVQ?oc=5)

- **OpenAI Lost More Money in 3 Months Than Anthropic Has in Its Entire History - and It Still Wants to Go Public. - 24/7 Wall St.**
  OpenAI lost more money in three months than Anthropic has in its entire history, yet everyone treats them like the default future. Burn rates this high require a special kind of magical thinking. Or an IPO before the math catches up.
  [Read more](https://news.google.com/rss/articles/CBMi5gFBVV95cUxONXBuWjFWdEswdUt3czM1RXVQTWVLdEhIQlJEWFpuaXhrSENZOGFfTjVWWHBiUGNLTHNjM3ZtakhOei1ydFBic0lHRUh1RkRSS1Nzb29ybFpXWHRnV09lTUxTTnBSQlkzckpXcUlCdmVSbFp3M3luWUx5Q0NYZlBYU0dKUnBDZE02NkNBYk5hTFhjZjdmY1l6ZkdWU3BfdXhiemQ5Z25UaG9BUXJ2LTBNQ1dtRl9ZRnAwQWszMEZPWFZaUXVYZjIydFZTSDhsRGlZVzVZdkpHMTFIYUgwNUJ1eXFWanFiZw?oc=5)

- **Anthropic, OpenAI and Other AI CEOs to Appear at February Hearing - The Information**
  The CEOs are heading to Capitol Hill in February for another round of theater disguised as oversight. Congress wants to regulate the future while barely understanding how their own calendar apps work. We get hearings instead of policy, and they get free press.
  [Read more](https://news.google.com/rss/articles/CBMikwFBVV95cUxNdnhqUVZDZzd6UzNFbmRMdjlsRUg5TnV6dXBpdUdFN1lsUmoxU3ZoUnpwUjkyVjV1R01ma0NKZHpua2lXZGRtcVZsVlhZeUJfQUN6UGctSzdQeVdXbk5UUm8wcDZfQnlwaXhWODRlVXhIWVVuWXc3QjhNSFprbENUeWQ5SHphbnU2c1hUYWxWbXNQc0E?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
