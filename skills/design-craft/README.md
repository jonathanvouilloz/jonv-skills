# design-craft

**English** | [Français](README.fr.md)

A design skill for coding agents. It takes a page or an app screen from the brief to a reviewed result: one clean sans, the real product animated in the hero, five motion rules, screenshots at several widths, then a review by a fresh agent. It never invents a metric, a testimonial or a client logo.

## Cost

It is thorough, so it is slow. On my test page (one run, Opus 5.5) it took 16 minutes and 7.01 $, the longest and most expensive of the five skills I compared. For a quick draft, pick a lighter skill.

## Install

```bash
npx skills add jonathanvouilloz/jonv-skills --skill design-craft
```

Or as a Claude Code plugin:

```
/plugin marketplace add jonathanvouilloz/jonv-skills
/plugin install design-craft@jonv-skills
```

Or copy `skills/design-craft/` into `~/.claude/skills/`.

## Use

```
design the landing page of this project with design-craft
```

Give it real material: a running product, images, two or three sites you like. Your agent needs a way to take screenshots.

## Credits

Rules paraphrased and merged from four public skills. Details at the end of `SKILL.md`.

- [Emil Kowalski's skills](https://github.com/emilkowalski/skills) (MIT)
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) (MIT)
- [Hallmark](https://github.com/Nutlope/hallmark) (MIT)
- [Impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0)

## License

MIT
