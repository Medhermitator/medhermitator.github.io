---
title: "Hello, world: why I'm starting a blog"
date: 2026-12-16
tags: [personal, meta]
---

This is the first post on my new blog. I plan to write here about analytics, business intelligence, operations research, and anything else I find interesting.

<!--more-->

## What to expect

A few topics I'd like to cover:

- Lessons from applying BI and analytics in consulting and industry
- Notes on optimization, like my old [Bixi Toronto maintenance routing project](/file/CIV499_ThesisPresentation_YuhongLiu.pdf)
- Short write-ups of tools I'm learning

## A quick example

Posts are plain Markdown, so code blocks work out of the box:

```sql
SELECT region, COUNT(*) AS trips
FROM bike_trips
GROUP BY region
ORDER BY trips DESC;
```

> "The harder you work, the luckier you are."

Thanks for reading. More soon!
