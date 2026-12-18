# Kokeboka

Oppskrifter i lesbar Markdown, med egne metadatafiler for bot og automatisering.

## Struktur

```text
Kokeboka/
├── README.md
├── AGENTS.md
├── recipes/
│   └── chicken-tikka-masala/
│       ├── recipe.md
│       └── metadata.yaml
├── templates/
│   ├── recipe.md
│   └── metadata.yaml
└── schemas/
    └── recipe.schema.json
```

## Oppskrifter

- [Basque Cheesecake (Brian Lagerstrom)](recipes/basque-cheesecake/recipe.md) – Baskisk · Dessert · Helgemat
- [Chicken Tikka Masala](recipes/chicken-tikka-masala/recipe.md) – Indisk · Kylling · Helgemat · Frysevennlig
- [Köfte med sprø poteter og tahini-yoghurt](recipes/kofte-med-poteter-og-tahini-yoghurt/recipe.md) – Tyrkiskinspirert · Lam · Helgemat
- [Pad kra pao med svinekjøtt og basilikum](recipes/pad-kra-pao/recipe.md) – Thai · Svin · Hverdagsmat og helgemat
- [Pasta med salsiccia og sitron](recipes/pasta-med-salsiccia-og-sitron/recipe.md) – Italiensk · Svin · Helgemat
- [Shawarma-bowl med sprøstekt tofu, hummus og tahini-yoghurt](recipes/shawarma-bowl-med-tofu/recipe.md) – Midtøsten-inspirert · Vegetar · Hverdagsmat

## Legg til en oppskrift

1. Opprett `recipes/navn-pa-rett/`.
2. Kopier `templates/recipe.md` til `recipe.md` og skriv den lesbare oppskriften.
3. Kopier `templates/metadata.yaml` til `metadata.yaml`, og fyll inn kategorier og ingredienser.
4. Hold ingrediensene i begge filene synkronisert.
5. Se [AGENTS.md](AGENTS.md) for regler.

Metadata valideres mot [JSON Schema](schemas/recipe.schema.json) etter YAML-parsing. Automatisk validering er ikke konfigurert.
