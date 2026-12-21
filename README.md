# Awesome Travel

![Status: developing](https://img.shields.io/badge/status-developing-yellow)

A travel knowledge bank built from hands-on experience, for travelers and their AI agents.

## Why this exists

I love traveling around the world, and personal agents like Muse and Dot come in very handy
for booking hotels and finding cool spots. But they often lack the detailed knowledge I need
to make a decision.

Take the trip from Aswan to Luxor in Egypt. The agent knew most of the temples along the way,
but it couldn't tell me which ones were worth visiting. Without real personal experience or a
credible source to draw on, it suggested some OK places but never mentioned standouts like
Esna Temple or Karnak Temple.

So I created this knowledge bank to help travelers like me find interesting spots through
hands-on experience, and to make traveling with AI better. Anyone who is interested is welcome
to contribute.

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
countries/
  Egypt/                    country
    transportation.md
    culture.md
    visa.md
    must-see.md
    Giza/                   state or province
      overview.md
      Giza-City/            city
        overview.md
```

## Adding notes

- Put each note at the broadest level where it is true. Country-wide train advice goes in
  `countries/Egypt/`; a tip about one city goes in that city's folder.
- Use one Markdown file per topic, with a clear name. Agents choose files by name.
- Use hyphens instead of spaces in names: `Giza-City/`, `must-see.md`.
- Add a date to anything that may go out of date, such as prices or opening hours.
- To add a place, create its folder inside `countries/` and put a Markdown file in it. No index needs updating.

## Contributing

Anyone who is interested is welcome to contribute. Please follow these rules:

1. Create a separate branch, then add or update the Markdown files you like, following the
   existing style.
2. Do not add ads, personal contact details or private information.
3. Do not add any links, for security reasons.
4. Stay neutral. Do not mention a company or product unless it is necessary for the trip, such
   as public transportation or the only bus between two cities. If you do mention one, add a
   `## Glossary` section at the end of that same Markdown file with a brief description:

   ```markdown
   ## Glossary

   - **Company or product name**: what it is, in one sentence.
   ```

5. Write in proper English.
6. Do not use swear words or inappropriate language.

For now, I review the contributions myself. Once we have enough contributors, I hope a
community can review the content together.
