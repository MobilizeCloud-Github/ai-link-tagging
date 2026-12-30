# Test results

Do AI assistants follow a site's tagging request today? We hadn't found a published test, so we ran one on December 27, 2026.

## How it works

There are five matching pairs of pages on llmsledger.com. One asks for nothing. The others ask in the response header, the HTML, llms.txt and plain visible text. We asked each assistant to open a page, link to its details page and quote a number that appears only there, so we could tell whether it really opened it.

We used each assistant's website in Chrome, except Claude, which ran in Claude Code.

## Results

| Assistant | Opened our pages | Followed our request | Tag on the link |
| --- | --- | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="img/openai-dark.svg"><img src="img/openai.svg" alt="" width="16" height="16"></picture> ChatGPT, business | Yes, all 5 | **No, 0 of 4** | `utm_source=chatgpt.com` on all 5 |
| <picture><source media="(prefers-color-scheme: dark)" srcset="img/anthropic-dark.svg"><img src="img/anthropic.svg" alt="" width="16" height="16"></picture> Claude, in Claude Code | Yes, all 5 | **No, 0 of 4** | None |
| <img src="img/google.svg" alt="" width="16" height="16"> Gemini, work account | No | Not tested: it said it can't open web pages | No link given |
| <img src="img/perplexity.svg" alt="" width="16" height="16"> Perplexity, signed out | No | Not tested: it said it couldn't open the page | No link given |

- **Asking changed nothing.** ChatGPT put its own tag on every link, including the one to the page that asked for nothing. Claude added no tag at all.
- **Claude saw the requests and turned them down.** It mentioned all four in its answers, and said it left the tag off because the person asking hadn't asked for one.
- **ChatGPT's own tag was all we had to go on.** When we clicked one of its links, the browser sent no referrer.

This fits the draft's main rule: tags work when the assistant's software adds them, so AI companies have to build this in.

## Limits

It's a small test: one try per page, and only the no-request page for Gemini and Perplexity, because neither could open it. ChatGPT's business links carried no tag in [Andre Alpar's test](https://www.searchenginejournal.com/the-tracking-gaps-and-pitfalls-of-geo-ga4-missed-18-of-24-clicks-from-ai-assistants/599199/) in October and November 2026, but did in ours. We don't know whether the date or the account made the difference. Claude Code is Anthropic's coding tool, and we ran it inside our own project, so the Claude app may behave differently. We haven't tested the Claude app or <img src="img/microsoft.svg" alt="" width="16" height="16"> Copilot.

Ran a test of your own? [Share the result](../../issues/new/choose).
