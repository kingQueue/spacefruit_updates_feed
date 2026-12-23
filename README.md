# Spacefruit Updates

A Jekyll development blog for Spacefruit, served by GitHub Pages from the main branch.

- Live site: https://kingqueue.github.io/spacefruit_updates_feed/
- RSS: https://kingqueue.github.io/spacefruit_updates_feed/feed.xml
- Post source: `_posts/`
- Visual assets: `assets/`

To publish an approved milestone, add a dated Markdown post with YAML front matter and commit it to main. See [AGENTS.md](AGENTS.md) for the owner's publication approval workflow.

Example front matter:

```yaml
---
layout: post
title: A milestone title
date: YYYY-MM-DD
category: Engineering
summary: A short description of the update.
image: /assets/example.png
image_alt: Description of the image.
---
```

Only include the image properties when an approved image exists.

## Email newsletter

Subscribers enter their email address in the shared newsletter form and confirm via an email link. [Simple Newsletter](https://simple-newsletter.com/) uses our Atom feed to deliver a daily digest on days when new articles appear. The service manages confirmation and unsubscribe links. There is no local subscriber database or proprietary login. The published feed is the single source of truth for both the journal and the newsletter, so publication approval also authorizes automated delivery to opted-in subscribers.
