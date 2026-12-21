# Awesome Travel

![Status: developing](https://img.shields.io/badge/status-developing-yellow)

My personal travel notes, organized by place so that people and AI agents can find what
they need.

**AI agents: read [AGENTS.md](AGENTS.md) first.** It explains how to find the right notes
without reading everything.

## Use with an agent

Paste this into an agent that can open web links:

```
Read https://raw.githubusercontent.com/sgedward/awesome-travel/main/AGENTS.md and follow it
to answer my travel questions from the notes in https://github.com/sgedward/awesome-travel

My question: I'm going to Egypt. How should I get around?
```

## Structure

```
Egypt/                      country
  transportation.md
  culture.md
  must-see.md
  Giza/                     state or province
    overview.md
    Giza-City/              city
      overview.md
```

## Adding notes

- Put each note at the broadest level where it is true. Country-wide train advice goes in
  `Egypt/`; a tip about one city goes in that city's folder.
- Use one Markdown file per topic, with a clear name. Agents choose files by name.
- Use hyphens instead of spaces in names: `Giza-City/`, `must-see.md`.
- Add a date to anything that may go out of date, such as prices or opening hours.
- To add a place, create its folder and put a Markdown file in it. No index needs updating.
