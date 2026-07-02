# Viral Topic Expander

`viral-topic-expander` is a Codex skill for expanding short-video and social-media topic ideas from a broad industry, niche, product, creator identity, or audience.

It turns inputs such as "海南创业", "会计实操", "母婴", or "AI 课程" into concrete, clickable, and shootable topic titles using reusable viral angles.

## What It Does

- Expands broad themes into specific short-video topics.
- Uses multiple viral angles instead of repeating one template.
- Filters forced, risky, unverifiable, or hard-to-shoot ideas.
- Adds practical shooting entry points for top-ranked topics.
- Works especially well for creator accounts, local-business content, course accounts, and niche industry accounts.

## Viral Angles

The skill includes an angle library covering:

- Prestige / top-tier
- Nostalgia / old times
- Contrast / opposition
- Negative extreme / worst-case
- Attraction / social judgment
- Curiosity / insider oddity
- Specific groups
- Cost / effort / face

See [`references/angle-patterns.md`](references/angle-patterns.md) for the full pattern library.

## Example Prompt

```text
Use $viral-topic-expander to expand topic ideas for my identity: I am in Hainan and I am building a startup.
```

Example output shape:

```text
Assumptions:
- The account is a Hainan-based founder or startup observer.

Top topics:
1. Many people come to Hainan to start a business, but their first mistake is treating it like a tourist city.
   Angle: Negative extreme / curiosity
   Why it may click: It hits a common misconception among non-local founders.
   Shooting entry: Compare tourist demand with long-term local demand.
   Risk / rewrite: Do not attack tourism; focus on "business cannot only look at surface-level foot traffic."
```

## Installation

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/Qianxiao7135/viral-topic-expander.git ~/.codex/skills/viral-topic-expander
```

Then restart Codex or reload your skills so `$viral-topic-expander` can be discovered.

## Repository Structure

```text
viral-topic-expander/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── angle-patterns.md
```

## Validation

This skill can be validated with the local `skill-creator` validator:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

Expected result:

```text
Skill is valid!
```
