---
layout: default
title: Contributing
nav_order: 4
---

# Contributing

Contributions are welcome — new questions, corrections, and recalled experiences.

## Guidelines

1. **Branch & PR** — create a branch, add content, open a pull request describing the change.
2. **Markdown** — one topic per file with a clear title and front matter matching the site.
3. **Anonymize** — no company-confidential details, interviewer names, or personal information.
4. **Accuracy** — tag uncertain answers with `> ⚠️ unverified` and cite sources.
5. **Structure** — put new site pages under `docs/` with `title`, `parent`, and `nav_order` front matter.

## Adding a question

Add a `###` question under the right topic page in `docs/`, followed by concise answer hints:

```markdown
### Qn. Your question here?
**Hints:** key point one, key point two, trade-off to discuss.
```

## Adding a page

```markdown
---
layout: default
title: Your Page
parent: Question Bank
nav_order: 8
---

# Your Page
...
```

Then open a PR. Maintainers review for accuracy and anonymization.

## Reporting errors

Open an issue with the page link and what should change. Corrections with a citation are processed fastest.
