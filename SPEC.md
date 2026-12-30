# AI Link Tagging, version 0.1

Draft for comment. Published December 27, 2026. No AI company has adopted it.

A website publishes the tag it wants on links to its pages. An AI assistant's own software adds that tag when it builds a link to the site.

## What a site publishes

The same line, in any of three places.

**In the page's response header**

```http
AI-Link-Tagging: utm_source={assistant}&utm_medium=ai-assistant
```

**In the page's HTML**

```html
<meta name="ai-link-tagging" content="utm_source={assistant}&utm_medium=ai-assistant">
```

**In llms.txt, below the summary**

```
Link tagging: utm_source={assistant}&utm_medium=ai-assistant
```

If they differ, the response header wins, then the page, then llms.txt.

The first two travel with the page itself. An assistant that links to a page has often just read it, even if it never opens llms.txt.

To ask for no tag, a site publishes `none` in place of the tag:

```http
AI-Link-Tagging: none
```

## What an AI assistant does

1. Replaces `{assistant}` with its own public domain, such as `chatgpt.com`, `claude.ai` or `perplexity.ai`.
2. Adds the tag in software when it builds the link. It doesn't leave that to the language model.
3. Keeps any tags already on the address and never overwrites them. ChatGPT does the opposite today: in [a December 2026 test of links pasted into it](https://aiseolabnotes.com/notes/chatgpt-overwrites-your-utm-source/), it replaced an existing `utm_source` 10 times out of 10, though it kept the medium and campaign.
4. Uses `utm_source={assistant}&utm_medium=ai-assistant` when a site says nothing.
5. Adds nothing when a site publishes `none`.
6. Keeps sending the referrer too, so one fault can't hide every visit. The referrer isn't part of the address, so unlike a tag, it doesn't travel with a copied link.

## Examples

These use `claude.ai` as the assistant's domain.

| The site publishes | Link before | Link after |
| --- | --- | --- |
| `utm_source={assistant}&utm_medium=ai-assistant` | `https://example.com/pricing` | `https://example.com/pricing?utm_source=claude.ai&utm_medium=ai-assistant` |
| Nothing | `https://example.com/pricing` | `https://example.com/pricing?utm_source=claude.ai&utm_medium=ai-assistant` |
| `none` | `https://example.com/pricing` | `https://example.com/pricing` |

## Limits that protect people

- The tag names the assistant only. It never carries the question someone asked, their account, or anything else about them.
- Only UTM tags and `ai_ref` are allowed, and `{assistant}` is the only blank. A site can't use the line to pass an assistant other instructions.
- It covers links to the site that published it, and no others.
- A tag is a label, not proof. Anyone can type one, and it stays on a link that someone copies and shares. In [Keisuke Watanabe's tests](https://arxiv.org/abs/2612.28568), ChatGPT also tagged every address pasted into it, even for pages that don't exist. So a tag alone can't show that the assistant recommended your page or that the click happened there. Don't pay commissions on it alone.
- A tag together with the assistant's referrer is better evidence of a click in the assistant. A missing referrer doesn't rule one out, though: in the same tests, all 20 clicks in ChatGPT's web app arrived with the tag and no referrer.

## Using it with ATAC

The [AI Traffic Attribution Convention](https://doi.org/10.5281/zenodo.21399490) (ATAC), a July 2026 draft from AIVO Standard, proposes one tag, `ai_ref`, for AI companies to add. A site can ask for both:

```
utm_source={assistant}&utm_medium=ai-assistant&ai_ref={assistant}
```

In `ai_ref`, `{assistant}` becomes the name on ATAC's own list, such as `claude`.

## Open questions

Version 0.1 doesn't settle these. [Comments are welcome](CONTRIBUTING.md) on any of them.

1. **Tags already on the link.** If an address already has a `utm_source` but no `utm_medium`, should the assistant add the missing one or leave the address alone?
2. **What counts as the same site.** Does a line on `www.example.com` also cover `shop.example.com`?
3. **Links that leave through a redirect.** Which site's line applies when a link goes to one site and lands on another?
4. **Pages the assistant hasn't opened.** Should it look for the site's line before linking, or use the default?
5. **Signed or fixed addresses.** Some links break when anything is added to them. Is `none` enough, or does the draft need another rule?
6. **Products from one company.** Should an assistant's web, desktop, phone and coding tools share one name, or be told apart?
7. **The default.** Should an assistant tag links to sites that have said nothing?
8. **Cited or pasted in.** Should the tag say whether the assistant offered the link itself or the person pasted it in? A fixed value such as `utm_content=citation` could do it. It uses a UTM tag, and it describes the link, not the person or their question. But today the tag names the assistant only, so that rule would have to change, and AI companies would need to agree on what counts as a citation. A copied link would still carry the value.

## Versions

See [CHANGELOG.md](CHANGELOG.md).
