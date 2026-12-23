# Crawler and coding agent controls

For a public documentation site, start with the **docs** preset.
For source files or art that must stay private, require authentication.
[The robots standard](https://www.rfc-editor.org/rfc/rfc9309.html#section-1)
asks cooperating crawlers to respect preferences. It cannot prevent a
download, control an existing clone, or revoke a separate license.

## Choose one preset

| File | Where to use it | Effect |
| --- | --- | --- |
| [docs/robots.txt](presets/docs/robots.txt) | Dedicated docs domain | Requests that 11 named agents or product controls exclude the whole host. Leaves ordinary search crawling available. |
| [project-path/robots.txt](presets/project-path/robots.txt) | Shared host | Same named rules under one URL prefix. Replace `/my-project/` with the published path. |
| [all-crawlers/robots.txt](presets/all-crawlers/robots.txt) | Site that does not want search traffic | Adds a wildcard exclusion for all cooperative crawlers, including ordinary search engines. |

### Install on a website

1. Check the existing file at the root of the published origin, for
   example `https://docs.example.org/robots.txt`. Preserve existing
   rules and sitemap entries. If a named group already exists, review
   its full rules and remove conflicting allowances only if appropriate.
   Specific groups can take precedence over wildcard rules.
2. Publish one merged UTF-8 plain text file at that URL. A project at
   `https://example.org/my-project/` needs the rules at
   `https://example.org/robots.txt`. Check redirects from the path
   without a trailing slash and cover separate download hosts as needed.
3. Reopen the published URL and check for a successful response with
   the intended text. Allow for crawler caches. Review access logs
   and provider documentation periodically.

Files inside a GitHub repository cannot set the rules for github.com
or raw.githubusercontent.com. A GitHub Pages project under a shared
account domain needs control of the domain root or a custom domain.
See [Google's placement and matching rules](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec)
and [the hosting notes](README.md#hosting-and-search).

## What the names cover

| Provider | Identifiers and limits |
| --- | --- |
| [OpenAI](https://developers.openai.com/api/docs/bots) | `GPTBot` addresses training and `OAI-SearchBot` addresses search. User-triggered `ChatGPT-User` requests may bypass these rules. |
| [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | `ClaudeBot`, `Claude-SearchBot`, and `Claude-User` cover training, search, and user requests respectively. |
| [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) | `PerplexityBot` is for search. `Perplexity-User` generally ignores robots rules on user requests. |
| [Common Crawl](https://commoncrawl.org/ccbot) | `CCBot` collects web pages for a public corpus. |
| [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers#google-extended) and [Apple](https://support.apple.com/en-ie/119829) | `Google-Extended` and `Applebot-Extended` control certain downstream uses of crawled data. They are product controls, so filtering HTTP request names alone will miss them. |

The two whole-site presets also include [Content Signals](https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/)
opposing AI training and live AI input. These optional signals have
limited support. The shared-host preset omits them to avoid expressing
a preference for unrelated projects. No preset guarantees exclusion
from AI summaries or removal of previously collected data.

## A notice for coding agents

Merge [the agent notice](examples/AGENTS.md.example) into the relevant project instruction files.
Keep existing project guidance. Common locations include
[AGENTS.md for Codex](https://developers.openai.com/codex/guides/agents-md/),
[CLAUDE.md for Claude Code](https://code.claude.com/docs/en/memory),
and [.github/copilot-instructions.md for GitHub Copilot](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot).

Instructions guide cooperating agents. They can be edited in a fork,
and some tools collect context before applying instructions. For
stronger control, disable unapproved integrations, limit repository
access, and give approved tools a separate workspace containing only
the files they may process.

## Stronger website controls

On a host you control, use server or CDN bot filtering to reject
identified automated requests. For example, [Cloudflare's managed
AI bot rule](https://developers.cloudflare.com/bots/additional-configurations/custom-rules/)
can block known crawlers. Check for false positives affecting normal
browsing, package downloads, and build systems. A client can spoof its
name. Keep sensitive files behind authenticated access regardless of
crawler settings.
