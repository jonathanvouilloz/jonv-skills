# design-craft

[English](README.md) | **Français**

Un skill de design pour agents de code. Il mène une page ou un écran d'app du brief au résultat relu : une police neutre, le vrai produit animé en haut de page, cinq règles d'animation, des captures en plusieurs largeurs, puis une relecture par un agent neuf. Il n'invente jamais un chiffre, un témoignage ou un logo client.

## Coût

Il est exigeant, donc lent. Sur ma page de test (un seul essai, Opus 5.5), il a pris 16 minutes et coûté 7,01 $ : le plus long et le plus cher des cinq skills comparés. Pour un brouillon rapide, prenez un skill plus léger.

## Installation

```bash
npx skills add jonathanvouilloz/jonv-skills --skill design-craft
```

Ou comme plugin Claude Code :

```
/plugin marketplace add jonathanvouilloz/jonv-skills
/plugin install design-craft@jonv-skills
```

Ou copier `skills/design-craft/` dans `~/.claude/skills/`.

## Utilisation

```
fais la landing page de ce projet avec design-craft
```

Donnez-lui du vrai matériel : un produit qui tourne, des images, deux ou trois sites que vous aimez. Votre agent doit pouvoir faire des captures d'écran.

## Sources

Règles reformulées et fusionnées à partir de quatre skills publics. Le détail est à la fin de `SKILL.md`.

- [Emil Kowalski's skills](https://github.com/emilkowalski/skills) (MIT)
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) (MIT)
- [Hallmark](https://github.com/Nutlope/hallmark) (MIT)
- [Impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0)

## Licence

MIT
