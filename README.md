<picture>
  <source media="(max-width: 600px)" srcset="img/banner-phone.png">
  <img src="img/banner.png" alt="AI Link Tagging, a draft standard. AI sent you a visitor. Your analytics said Direct. A click from Claude today arrives as example.com/pricing and is filed as Direct. If Claude followed the draft, the link would carry utm_source=claude.ai and utm_medium=ai-assistant, and be filed as AI Assistant." width="100%">
</picture>

# AI Link Tagging

**A draft standard for labeling the links people click in AI assistants, so websites can see which visits AI sent them.**

Status: **version 0.1, a draft for comment**, published December 27, 2026. No AI company has adopted it, so publishing the line on your site won't change your reports yet.

- [Read the draft](SPEC.md)
- [See the test results](TESTS.md)
- [Comment on it](CONTRIBUTING.md)
- [Read the background on llmsledger.com](https://llmsledger.com/ai-link-tagging)

## The problem

Someone asks an AI assistant a question, sees your site in the answer and clicks. Often nothing on that click says where it came from, so your analytics files the visit under Direct.

In a small test by Andre Alpar in October and November 2026, [Google Analytics filed clicks from 18 of 24 AI setups as Direct](https://www.searchenginejournal.com/the-tracking-gaps-and-pitfalls-of-geo-ga4-missed-18-of-24-clicks-from-ai-assistants/599199/).

<picture>
  <source media="(max-width: 600px)" srcset="img/direct-visits-phone.png">
  <img src="img/direct-visits.png" alt="Table of 24 AI setups and how Google Analytics filed a click from each. Personal ChatGPT was filed as AI in all four places tested, and Gemini in Chrome and Firefox. The other 18, including business ChatGPT, Codex, Claude and personal Copilot, were filed as Direct." width="100%">
</picture>

Each AI company picks its own label, or none, and can change it overnight. There isn't one agreed way to do it.

## The idea

The draft splits the job in two:

1. **Your site says which tag it wants**, in one line.
2. **The AI assistant's own software adds it** when it builds the link. The language model isn't asked to remember.

<picture>
  <source media="(max-width: 600px)" srcset="img/how-it-works-phone.png">
  <img src="img/how-it-works.png" alt="Three steps. 1: your site says which tag it wants. 2: the assistant’s software adds it to the link. 3: your analytics can see the visit came from AI instead of filing it as Direct." width="100%">
</picture>

The line uses UTM tags, which analytics tools already read:

```
utm_source={assistant}&utm_medium=ai-assistant
```

A click from <picture><source media="(prefers-color-scheme: dark)" srcset="img/anthropic-dark.svg"><img src="img/anthropic.svg" alt="" width="16" height="16"></picture> Claude would then arrive like this:

```
https://example.com/pricing?utm_source=claude.ai&utm_medium=ai-assistant
```

The tag names the assistant and nothing else. It never carries the question someone asked, their account, or anything else about them.

## How to help

We'd most like to hear from people who build AI assistants, run analytics or run websites. **What would stop you using this?**

[Open an issue](../../issues/new/choose) to comment, or email [website@llmsledger.com](mailto:website@llmsledger.com?subject=AI%20Link%20Tagging) if you'd rather not post in public. The [open questions](SPEC.md#open-questions) are a good place to start.

## Related work

The closest effort we know of is the [AI Traffic Attribution Convention](https://doi.org/10.5281/zenodo.21399490) (ATAC), a July 2026 draft from AIVO Standard. It proposes one tag, `ai_ref`, for AI companies to add. AI Link Tagging adds a way for a site to say which tag it wants, and [a site can ask for both](SPEC.md#using-it-with-atac).

## License

Written by [Rob Carroll](https://llmsledger.com/about#rob-carroll) and published by [LLMs Ledger](https://llmsledger.com). Free to use, share and adapt with credit, under [CC BY 4.0](LICENSE).

The company logos in `img/`, including those inside the pictures, belong to their owners and aren't covered by that license. They show which tool is meant, and don't mean that any company supports this draft.
