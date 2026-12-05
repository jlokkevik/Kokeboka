# Kokeboka

Personlig oppskriftsarkiv i Markdown. Hver oppskrift har YAML front matter for filtrering og senere bruk i en bot.

## Struktur

```text
Kokeboka/
├── README.md
├── AGENTS.md
├── recipes/
│   └── chicken-tikka-masala.md
├── templates/
│   └── recipe.md
└── schemas/                  # planlagt: recipe.schema.json
```

## Oppskrifter

- [Chicken Tikka Masala](recipes/chicken-tikka-masala.md) – indisk, kylling, helgemat, frysevennlig

## Legg til en oppskrift

1. Kopier [oppskriftsmalen](templates/recipe.md) til `recipes/navn-pa-rett.md`.
2. Fyll ut YAML-feltene øverst og selve oppskriften på norsk.
3. Bruk flere kategorier etter behov: `cuisine`, `protein`, `categories` og `tags`.
4. Hold YAML-listen `ingredients` og ingredienslisten i teksten synkronisert.
5. Følg [instruksjonene for agenter](AGENTS.md).

Eksempel på tagger: `everyday` (hverdagsmat), `weekend` (helgemat), `family-friendly`, `freezer-friendly`, `batch-cooking`.

Det maskinlesbare JSON-skjemaet er planlagt, men ennå ikke lagt til.
