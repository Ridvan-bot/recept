# Receptindex

Alla recept ligger under `recipes/<kategori>/` som Markdown.

## Kategorier
- `vardagsmat/` — middagar för vanliga dagar (även snabba rätter)
- `bakverk/` — fika och bak
- `jul/` — julmat och högtidsdukning

## Lägga till nytt recept
1. Kopiera `templates/recept.md`
2. Spara under rätt kategori med kebab-case-filnamn
3. Lägg gärna in receptet i `state/popularity.json` med `cooked: 0`, `liked: 0`

Se även `AGENTS.md` för hur receptboten använder korpusen.
