# agency-positioning-research

Researches peer sites, ads, landing pages and claims before you rewrite a service business's homepage and offer.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/agency-positioning-research ~/.claude/skills/agency-positioning-research
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Node.js 18 or newer and Puppeteer for the page-layout script: `npm install puppeteer` in the folder you work in (it downloads its own Chrome).
- A browser for reading peer sites and the public Meta Ad Library (no login needed to browse).
- Your own live site, your real fee model and the client results you are allowed to show.

## First run

```bash
mkdir -p ~/positioning && cd ~/positioning
npm install puppeteer
node ~/.claude/skills/agency-positioning-research/scripts/page_facts.cjs https://www.python.org --out python.json --shots shots/
```

You should see `wrote python.json`, then one line each for desktop and mobile with page height, sideways overflow, H1 position, CTA count and position, forms and WhatsApp links, and four screenshots in `shots/`. Then in Claude Code, say: "Run positioning research for our agency site <URL>. We want to sell <service> to <buyer>."

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
