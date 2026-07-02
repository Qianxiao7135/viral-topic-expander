---
name: viral-topic-expander
description: Expand short-video or social-media topic ideas from an industry, niche, product, audience, or creator account using reusable viral angles such as prestige, nostalgia, contrast, negative extremes, attraction/social judgment, curiosity, specific groups, and cost. Use when the user asks for 爆款选题, 短视频选题, 账号选题, 内容方向, 选题扩展, 行业选题, or wants many concrete topic titles from a broad theme.
---

# Viral Topic Expander

Use this skill to turn a broad industry or niche into concrete, clickable, and shootable short-video topic ideas. Do not only fill sentence templates. Select suitable viral angles, adapt them to the user's account context, and filter out forced or unsafe ideas.

## Quick Workflow

1. Clarify only if a missing constraint would materially change the result: platform, target audience, account tone, product/service, forbidden topics, or desired quantity.
2. If the user provides only an industry, proceed with reasonable assumptions and state them briefly.
3. Read `references/angle-patterns.md` when generating or evaluating topics.
4. Pick 4-8 suitable angles from the angle library. Skip or soften angles that do not fit the industry.
5. Generate concrete topic titles with a specific object, group, action, scene, or comparison.
6. Filter the list for credibility, shootability, novelty, audience fit, and risk.
7. Return a ranked shortlist with practical shooting entry points.

## Input Interpretation

Treat the user's input as one or more of:

- Industry or niche: e.g. accounting training, fitness, maternity, photography, home renovation.
- Audience: e.g. beginners, new moms, small-business owners, college students.
- Account goal: e.g. attract traffic, sell course, build trust, increase comments.
- Style boundary: e.g. conservative, strong conflict, funny, professional, emotional.

If the input is too broad, generate across multiple sub-scenes first. Example: "education" can split into parent anxiety, student habits, tutoring choices, exam preparation, teacher perspective, and cost traps.

## Topic Generation Rules

- Make each title about a concrete object or scene. Avoid abstract titles like "The worst accounting practice"; prefer "New accountants lose a month on these 5 invoice mistakes."
- Keep the promise visible. The viewer should immediately know what they will learn, compare, avoid, or be surprised by.
- Prefer titles that can be filmed with examples, props, screenshots, role-play, street interviews, ranking, before-after, or story narration.
- For professional or trust-heavy industries, use conflict and curiosity without fabricating claims or attacking real people.
- Produce more raw ideas than requested, then rank and trim.

## Output Contract

Unless the user asks for another format, output:

```text
Assumptions:
- ...

Top topics:
1. Title
   Angle: ...
   Why it may click: ...
   Shooting entry: ...
   Risk / rewrite: ...

Backup ideas:
- ...

Best 3 to test first:
1. ...
```

For large requests, group by angle:

```text
Prestige / Top-tier:
- ...

Contrast:
- ...
```

## Quality Gates

A good result must:

- Include specific titles, not only directions.
- Cover multiple viral angles instead of repeating one pattern.
- Explain why the top ideas may attract clicks.
- Flag risky, exaggerated, vulgar, unverifiable, or brand-damaging ideas.
- Avoid forced template use when an angle does not fit the industry.
- Include at least one practical shooting entry for each top-ranked idea.

## Failure Modes

Avoid:

- Fabricating rankings, prices, celebrity facts, medical claims, legal claims, or financial results.
- Turning every topic into outrage, gender conflict, or embarrassment.
- Using sexualized attraction angles for minors, sensitive health situations, or unsuitable professional contexts.
- Producing titles that are clickable but impossible for the creator to film.
- Copying the angle patterns verbatim when a natural rewrite would be stronger.

