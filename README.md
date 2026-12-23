# No External AI Source Licensing Policy

**Version 1.0** · [Copy the policy](template/LICENSE) · [See the examples](EXAMPLES.md) · [Configure crawlers](CRAWLERS.md)

A source-available policy for software projects that welcome independent add-ons and require written permission for external AI assistance. Authors reserve all rights except those granted in the policy, in separate agreements, or by law.

## Use it in a project

1. Check that the rights holders authorize these terms for the code and assets. Keep third-party notices and licenses intact.
2. Copy [template/LICENSE](template/LICENSE) into your project root as `LICENSE`. Review any existing license before replacing it.
3. Fill in the six bracketed fields at the top. The [worked example](EXAMPLES.md#project-details) shows what goes in each field.
4. Link the license from your README and include it with distributions. When shipping compiled code, provide editable source for that exact build, including build and installation instructions.
5. Optionally merge the [agent notice](examples/AGENTS.md.example) into your project instructions. For a searchable documentation site, start with the [standard crawler preset](presets/docs/robots.txt).

The template is meant to be copied and filled in for your own project. Someone redistributing a project already covered by this policy must keep its original identity, approvers, and terms under section 3.

## What the policy allows

| Activity | Conditions |
| --- | --- |
| Use the software or host a server | All official features and bundled assets are available for normal use. |
| Build and sell an independent extension | Choose your own license. You may reference installed assets at runtime. |
| Sell a modified build | Retain notices, identify changes with dates, use the same policy, and supply matching source at no extra charge. Recipients can redistribute it. |
| Modify code privately | No publication requirement. AI and asset restrictions still apply. |
| Search the web or a repository | Ordinary indexing, ranking, links, and brief snippets are permitted. |
| Ask an AI to review or port project code | Authorized internal work is covered. External users need prior written approval for the specific task. A fork inherits no approval. |
| Scrape code or train a model | External assistance approval does not permit either activity. |
| Bundle assets with an add-on or use them in a fork | Obtain express written permission from the relevant asset owners first. |

## Hosting and search

Public hosting can grant separate rights. For example, [GitHub's standard terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) address forking and AI training in sections D and J. Check the agreement that governs your account before publishing.

The examples in this folder are inactive. A website's `robots.txt` can signal crawler preferences only when deployed at the site's root. A project repository cannot set those rules for github.com. See [crawler and agent controls](CRAWLERS.md).

## Important notes

- **Classification.** This custom policy is source-available. Its AI restrictions fall outside the [Open Source Definition](https://opensource.org/osd) and the [free software definition](https://www.gnu.org/philosophy/free-sw.html). Use the full policy name in project metadata.
- **Origins.** [GPLv3](https://www.gnu.org/licenses/gpl-3.0.en.html) informed the distribution terms. [MITNC](https://github.com/the-shop/mitnc) informed the AI restrictions. This is a separate policy. Do not use a GPL or MIT license identifier for it.
- **Upstream material.** Review contributor rights, dependencies, and existing grants. Adding this policy to GPL-covered code cannot by itself impose additional restrictions on GPL recipients. See [GPLv3 sections 7 and 10](https://gcc.gnu.org/onlinedocs/libstdc%2B%2B/manual/appendix_gpl.html).
- **Legal review.** This template is supplied as is. It is not legal advice. Have qualified counsel review it for your jurisdiction and circumstances, especially the AI restrictions and fallback in section 8.
