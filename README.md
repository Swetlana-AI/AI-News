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

## Latest run · 2026-12-31

- **Elon Musk’s SpaceX Caught Using Rival AI Models to Train Grok, Report Says - Forbes**
  SpaceX apparently used Claude to train Grok until Anthropic pulled the plug. Stealing your rival's output to train your own models is the digital equivalent of shoplifting from the store across the street and hoping the manager is blind. Of course, Musk claims he cut them off first, which is a neat narrative trick when you get caught with your hand in the cookie jar.
  [Read more](https://news.google.com/rss/articles/CBMizgFBVV95cUxPSjl5UWlQWExJTEhIOHJCM09CbnVydE9TYUY4dnhkSWNWcDB2WHA0OW1fZG1JUTgwSzdJQzdTakxueTRxM2g2bHRIOVlvZ1BubUpWSVFwOG5xWWQ0TUJCMWZISGlVUjRNVXJqS3pISVUxanlFdnJ5V2VKUFZHZldXNTQ0YmZtbG40MTQ4S0NpM280aFpXSWRpOV9VTDBRMTJsamNTRmI2VXQxTWd6VUdjLXFJX0ZaT0VqMGRVNk5IaEJMZEYwTm5xOVZyd1B2Zw?oc=5)

- **Claude users are canceling in fury over Anthropic's hidden tracking tool - Axios**
  Anthropic quietly shipped a desktop tool that scanned user devices and immediately acted surprised when people got angry. Companies sell safety until safety requires looking at what is actually on the user's hard drive without asking. Trust is easy to manufacture in slide decks and much harder to maintain once the telemetry logs leak.
  [Read more](https://news.google.com/rss/articles/CBMihgFBVV95cUxQTWh6MERXandLRWtJY0JUOC04X2hYS0lZT2xZbkE2NzFQeHVleHdSc0Q5R1lWd2dyQXhSTTBxLXphbFZsSXdsbW5NRnBDcTg0R0k2WWwwV1JzaGZyTVZmZklqaVcwblJJVnNHNXNueWRpVUE4b2NZXzBSUGRMTE5nelRqQndfUQ?oc=5)

- **EXCLUSIVE: Anthropic saw unsuccessful hacking attempts around same time as Google AI breach, person says - Reuters**
  Anthropic and Google both faced targeted cyberattacks aimed at code theft within days of each other. The supply chain for frontier models is just a digital highway patrolled by state actors and corporate spies who want the weights without paying the compute bill. Security is no longer a backend chore. It is the entire business.
  [Read more](https://news.google.com/rss/articles/CBMi0gFBVV95cUxNX05MT29RcFNrRTZMVUxnZ1FTaTdaSnJVZFU3UVdwU0xqdUNmUVF6OU5Md3Q4aTBGU2dueVJNNGpkSEpMM3VNOWNZUUk5emltUXZnNzVnSkNNZzdKdUZHY1hna2p1UHA3VTd3MVEteVFIWW1XMUxac01qWnJ2a0ZpbjhLWlFtRTdheXJNcVhHdFdJOThEZlNKOU1jeS0xb2NGNHVMYjBTZ2p3Sm9ESFRzNmxFYmJ2eUs2aDNhQ1hlMG1MNlQwcDRKTlBGdnBZRUFyRGc?oc=5)

- **Oracle lines up to $15.7 billion from Broadcom for OpenAI chips, report says - CNBC**
  Oracle is lining up billions from Broadcom to buy OpenAI chips while OpenAI's lenders start turning the screw. Everyone is borrowing astronomical sums to buy silicon that will be obsolete before the depreciation cycle even clears. This is not a market. It is a capital bonfire with good press.
  [Read more](https://news.google.com/rss/articles/CBMigAFBVV95cUxQV2VEaTR6SlN3cmV5bEhfRE5vMUFRbll1dklVS1FmZjBQR1NSajY4c3BXekpVZWJncGpZSG9xa3ZEdWgzN0FyYkF1X2s2NGxETjlkOU5OOFhNbWwzNjh5VjhfQV9DYVQyY3ZCWFkybDZqRGoxbElzcnEtSGg3Umw1R9IBhgFBVV95cUxPWHZuLXpLU01HTzlDYUtadGZiUjhmZk5RemFsc0JiX09ZbUhheTlFd0ZDVVZRYU9uRm5wOHltUmRJV3FaSUxCeDJIUlFnazRka0xaSG9Yb2xiTkZmdVlfZTFreDFBckR4ckt6bGFkS3g5U0d5OWoyYi03aEhoV0h2WENtQ2xDZw?oc=5)

- **Former OpenAI, Anthropic researchers detail effort to lower safety standards, court documents show - Reuters**
  Court documents show former researchers from OpenAI and Anthropic detailing efforts to systematically lower safety standards. Ethics departments are often just speed bumps placed in the hallway of a race car track. When the valuation crosses a certain threshold, the alignment checklist becomes a suggestion.
  [Read more](https://news.google.com/rss/articles/CBMiywFBVV95cUxPdGEtejJNeHlDd2I2clJMakdCaHlLWFFtdW95UnNzR1pEelU0cUYwbWZqUHJLZ3pGWUpnNWRBTTlIS1ZRZ1UzVVlZeENWWFhzM1E1TVU3dlE3Y05mdUN6ZHgzeXRSXzVaOVdHc2tUNEw0bW9sXzJXYkppOHU1TjF5R0UyVWZ2RkQ1OWtwQno0dDd4ZXRiVmE5Rjk0NlB0UnNJRTU5VlI3a1JOMEpCdUw4OTE4bzJyR09YbWpLd0VDT01jLXYwM1E1UjBkaw?oc=5)

- **Hedge fund Citadel pays its data scientists more than OpenAI - eFinancialCareers**
  Hedge fund Citadel is paying data scientists more than OpenAI can manage. The top tier of talent is drifting toward finance because even building artificial general intelligence loses its glamour when the fund next door offers liquid cash instead of equity lottery tickets. Greed remains a reliable compass.
  [Read more](https://news.google.com/rss/articles/CBMiogFBVV95cUxNWS1OaFdRWV9PUU9felJaaV9yZWM2VVNNdHlzWWJVQUQ0NTVwRm8ySXFySlBnczJmMWd3UHZDZzhfRUNCbjFGZ0VKc3V4WUVDUUhzUGRiUlB6eEswSGNJRXdIU1Y2bjdtVVc2Z093WE9RQXRIdXpzWk5WcjdOZXRMc29uTmNIcF9pS3NSbDFoNmFkNVdXWG1OVUQyNU92YUFseHc?oc=5)

- **Introducing GPT-Live-1.2 with full-duplex video - OpenAI**
  OpenAI dropped a full-duplex video model while everyone else is distracted by corporate espionage and stock volatility. They keep shipping features that make the interface feel less like a tool and more like an interlocutor. We are slowly sleepwalking into a world where we prefer machines to answer our phone calls.
  [Read more](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5HMGFwSXJlaGdjcTh2Q01aVkR4QnhUMnRpejMwajNTdnhVeENZTUlSbEstb1pKZ2M2Vl9NX1VFNXljZHFnQ3ExWTRURmJOeXhBWkoxTXRhMmtobllzbENV?oc=5)

## Archive

- [December 2026](news/2026-12.md)
- [November 2026](news/2026-11.md)
- [October 2026](news/2026-10.md)
- [September 2026](news/2026-09.md)
- [August 2026](news/2026-08.md)
- [July 2026](news/2026-07.md)

<!-- digest:end -->
