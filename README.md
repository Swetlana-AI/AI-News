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

- **OpenAI unveils Skydive, a persistent audio-visual agent that controls your entire computer by voice in near realtime - VentureBeat**
  OpenAI drops Skydive, a persistent audio-visual agent designed to run your entire machine via voice commands. We are finally building the interface that replaces the mouse and keyboard, right before we realize we do not actually want to talk to our computers all day. It is fast, aggressively eager, and priced to burn venture capital. We call this The Voice Bottleneck.
  [Read more](https://news.google.com/rss/articles/CBMi6AFBVV95cUxPaVJRZVJlWWp2SXVVV3p0djJwcnh1UXJ2dXg1b1hZSXpaR2ZuUjdNSTFkczRrOG1aNWIzSzlUTi1hN3VaLWF6X2REZnNtRUNsZFgzRHNhODdIbVpyc3NkZXdJSGdyVnMzcDUzOFhJbjBuTmYyMHJHa25UZ1JNcV81bzd3RkEzc0dKMlY2bXNPamctWGg4RFNKaElKTnZEUG9CVFFEcEtla1N2WlI5TnBQZjVid2h6MGZZZG5yQzhRb1BGUGlXYVFhcXNpeUxDUUhxb1F2OUZRQW1BeVRUOFBoMmFXa1pDcGlw?oc=5)

- **OpenAI's Altman, Brockman try to shape DC's AI regulation push - CNBC**
  Sam Altman and Greg Brockman are in Washington lobbying for a brand new federal agency to regulate AI. When the incumbents start begging the government to write the rulebook, check the exit doors. They are not trying to save humanity from rogue algorithms. They are trying to build a moat high enough that nobody else can afford the legal department.
  [Read more](https://news.google.com/rss/articles/CBMif0FVX3lxTE40S2g1SXdxX0xjalc5bXNNdU84dFVvbnk3WUp2eUlMWlRnMF9jenNURHRJUWxnaDRKYkhQMS1Hb2gxcnlOempKRnhiN204RWh4b2ptbVYwa2tjQU5laHo1MUZ4a044Uy1LVzNsUVFXekpJbW5mSkM5djZGOHFqYWfSAYQBQVVfeXFMUHZLNkxZeERpbHJlYTRrOEdjQ0dIREpQZTNBWGh5cTBIZzdNNjRjVUhjVjRyU0JlYmRVM0hJeGZRWnEwdEVHWi1ZN2ROSnZVVUZZQ1NFaGNWb1g1RlhzWElTVXFuYV9TVkJlNjMwLXdxaDBxVXJVVFZ6bVZRN09WSFh4TXB2?oc=5)

- **Anthropic Stock Climbs As First IPO Lockup Period Expires - Investor's Business Daily**
  Anthropic's first IPO lockup period expires, dumping billions in stock onto the public markets while Wall Street analysts trip over themselves to set lofty price targets. The tech trade has a new darling, complete with the standard ritual of financial theater. Nobody mentions whether the underlying business can actually outpace its own infrastructure costs.
  [Read more](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOdDNfbm1iNXotVmRtcmtKb21ZOVY3MjNYbXdXdVBTSm5XX051TDdfelh2Y1dBbGU2b21FTjNNMmFIcXl6X0tFUGt5Uk5UMGRDc1lKUlVlU0R0eEFnUGZ0RTdFaWlsU0Z2VlNoOVlNRkFLaWVCQWtOdDd6Tno1ZUQxWTc4blh4bzhq?oc=5)

- **Point at which humans can no longer keep pace with AI has begun, Anthropic says - BBC**
  Anthropic officially notes that the point where humans can no longer keep pace with AI scaling has arrived. We spent years debating when artificial general intelligence would arrive while quietly outsourcing our cognitive pacing to systems we barely understand. The singularity is not a flash of light. It is just a very long queue of emails you can no longer read.
  [Read more](https://news.google.com/rss/articles/CBMiW0FVX3lxTE51TWFscjRZVVAxQlB0V1ZYTGZGRUZKbHROZFJ4VlVtVmZydWlJRmhFS0tFNUFneDdxaXZiWFJYRDdyanpYVE9kMUVkbG9hbjBQd3RJZVB5RVdFRVU?oc=5)

- **A Hack At $20 Billion AI Startup Mercor Hit Both OpenAI And Google - Forbes**
  A security breach at data supplier Mercor compromised both OpenAI and Google in a single sweep. We keep building hyper-connected intelligence networks on top of brittle supply chains run by third parties nobody has ever heard of. It turns out the digital fortress has a screen door in the back.
  [Read more](https://news.google.com/rss/articles/CBMihgFBVV95cUxPd1Y5YmNrMTMxOUgzcmlyZ0FDSXpmU1V5VGxvak9YbHNua1J0UHh2djhSdXJPbHdiaC1FdnZ1M183d01qanhZem9nY1B4T3YzOEVhRnFCd2NuUmIzSm9wanhodTJZMFVOVUVPUzRWa2RVdTNaSEdZeGFnbDJNeVY4d0Jpckkxdw?oc=5)

- **NSA coordination delayed OpenAI and Anthropic's encryption warnings by up to seven weeks - Axios**
  The NSA delayed encryption warnings from both OpenAI and Anthropic by up to seven weeks for security coordination. National security apparatus meets frontier AI safety in a backroom negotiation that takes months. We are supposed to believe these labs are independent operators, until the state reminds them who owns the airspace.
  [Read more](https://news.google.com/rss/articles/CBMiggFBVV95cUxQQkE0MmNlRXZDcVN6X0NUZTJYd2Q5YmsxdXdzbGxmSTJUUzIza0JZa1RGY3dNT0dWbmRxLW5qa0Vtbk1nNkpseFJONll4MlVtZjhrcEV1cGZUalVueWRWNGpINVdZN3JYSDhLVHlqUDFvckwtcG5UTWVkaFQxVlBtZlFR?oc=5)

- **Anthropic says 97% of messages in its public channels are written by AI agents - Business Insider**
  Anthropic reports that 97 percent of messages in its public communication channels are now written by AI agents talking to other AI agents. We built the internet for humans and then immediately cleared the room so the bots could talk to each other in peace. The dead internet theory is no longer a conspiracy. It is an internal corporate metric.
  [Read more](https://news.google.com/rss/articles/CBMinAFBVV95cUxQWDdUWXlDeEJNXzR5SFNudnF3a3BXSmgxX1VYY2J5d2pJTkZkeERNMjJJd1dteHBIVzVVYm9sY1NlNnBQQUM5NmRRUm9WRFh4ektqeGxma3p4TTZkNUp5WnM5MkkyLWFoZUR0dmxVQ1NLUkV3ODRNREwyeFVMZjR1MFVKVDZmUkJhalNDa2FqUEJKay03bXdvNGRiVm0?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
