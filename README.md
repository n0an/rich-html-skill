<h1 align="center">Rich HTML Agent Skill</h1>

<p align="center">
    <img src="https://img.shields.io/badge/output-HTML-58a6ff.svg" alt="HTML output" />
    <img src="https://img.shields.io/badge/diagrams-Mermaid-a371f7.svg" alt="Mermaid" />
    <img src="https://img.shields.io/badge/license-MIT-lightgrey.svg" alt="MIT License" />
    <a href="https://agentskills.io/home">
        <img src="https://img.shields.io/badge/Agent%20Skills-Compatible-purple.svg" alt="Agent Skills Compatible" />
    </a>
</p>

An agent skill that makes AI coding agents like Claude Code, Codex, Cursor, and Gemini present their work as a polished, self-contained **HTML deck or document** instead of plain Markdown - with Mermaid diagrams, styled cards, tables, callouts, a cohesive dark theme, and download buttons for the files a run produced.

It uses the [Agent Skills](https://agentskills.io/home) format, so it works smoothly with Claude Code, Codex, Gemini, Cursor, and more.

## Why HTML over Markdown

Markdown is clean, but flat. It cannot draw a diagram, lay out a card grid, color-code a callout, run as a navigable slide deck, or hand you a download button for a result file. After a long, intensive run - a research loop that tried 200 ideas, a multi-hour build, a deep refactor - the most useful thing an agent can hand back is an HTML deck: clear slides, honest reflection on what worked and what did not, and buttons to grab the best artifacts. Page through it with a coffee.

## What It Produces

Two self-contained output profiles, each a single `.html` file that opens in any browser:

- **Deck** - fullscreen slides with keyboard / click / swipe navigation, a progress bar, and a counter. For recaps, showcases, pitches, and research-loop reviews.
- **Document** - one long scrolling page with sections, tables, legends, and inline diagrams. For architecture write-ups, reports, specs, and references.

Both share a GitHub-dark design system and support:

- **Mermaid diagrams** - flowcharts, sequence diagrams, dependency graphs, themed to match the page (with the slide-visibility render gotcha already solved).
- **Cards, big-stat numbers, callout notes, pills, flow steps, tables** - expressive layout out of the box.
- **Download buttons** - link the best experiment, result JSON, or full log straight from the page; serve it on a local port and the buttons just work.

## Installing

You can install this skill into Claude Code, Codex, Gemini, Cursor, and more by using `npx`:

```bash
npx skills add https://github.com/n0an/rich-html-skill --skill rich-html
```

If you get the error `npx: command not found`, it means you don't currently have Node installed. You need to run this command to install Node through Homebrew:

```bash
brew install node
```

And if *that* fails it usually means you need to [install Homebrew](https://brew.sh) first.

When using `npx`, you can select exactly which agents you want to use during the installation. You can also select whether the skill should be installed just for one project, or whether it should be made available for all your projects.

### Alternative install methods

**Claude Code:**

```bash
/plugin install n0an/rich-html-skill
```

**Gemini:**

```bash
gemini extensions install https://github.com/n0an/rich-html-skill.git --consent
```

Alternatively, you can clone this whole repository and install it however you want.

## Using Rich HTML

The skill is called Rich HTML, and can be triggered in various ways. For example, in Claude Code you would use this:

> /rich-html

And in Codex you would use this:

> $rich-html

In both cases you can add instructions. For example, `/rich-html Make a deck of what we shipped this session` on Claude, or `$rich-html Turn this architecture doc into a rich HTML page` in Codex.

You can also trigger the skill using natural language:

> Create an HTML deck of the work we just did, with download buttons for the results.

## What's Inside

- `rich-html/SKILL.md` - the entry point: workflow, core instructions, and where to save output.
- `rich-html/references/` - the design system, deck and document anatomy, Mermaid guidance, and a content guide for structuring showcases and research-loop recaps.
- `rich-html/assets/` - ready-to-fill `deck-template.html` and `document-template.html`. Copy one and replace the placeholders.

## Contributing

Contributions are welcome - whether adding components, improving the templates, or fixing typos.

- Keep Markdown concise. There is a token cost to using skills, so respect the token budgets of users.
- Do not repeat things LLMs already know. Focus on the design system, the templates, and the gotchas.
- All work must be licensed under the MIT license.

## License

Available under the [MIT License](LICENSE), which permits commercial use, modification, distribution, and private use.
