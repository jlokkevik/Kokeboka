# Instruksjoner for agenter

Dette repositoryet er en personlig kokebok. Oppskriftene skrives på norsk og lagres i `recipes/` som Markdown med YAML front matter.

## Regler
- Følg `templates/recipe.md` for nye oppskrifter.
- Bevar faktiske ingredienser, mengder, temperaturer, tider og fremgangsmåte ved redigering; ikke endre dem uten grunnlag.
- Metadata bruker engelske nøkler og verdier med små bokstaver og bindestrek.
- Kategoriser på flere akser: `cuisine`, `meal_type`, `protein`, `categories` og `tags`. Ikke lag mapper per kategori.
- Bruk `weekend` for helgemat, `everyday` for hverdagsmat.
- Tid oppgis i minutter; mengder i g, kg, ml, dl, stk, fedd eller cm.
- `ingredients` i YAML er maskinlesbar fasit. Den synlige ingredienslisten i Markdown skal alltid stemme med denne.
- `servings` gjelder voksenporsjoner; barn kan spise mindre.
- Skille mellom aktiv tilberedning, koketid og marinering. Marineringstid er ikke inkludert i total tilberedningstid.
- Oppgi eksplisitt når en ingrediens er valgfri og når bare en del av en tilberedt komponent brukes.
- Bruk nøyaktige, konkrete instruksjoner for trygg håndtering av kjøtt, avkjøling og oppbevaring.
- Ikke finn på kilde, næringsinnhold eller testresultater. Oppgi kilde når kjent.
- Hold oppskriftene konsise og praktiske.

## Felt
Se `schemas/recipe.schema.json`. JSON Schema definerer front matter etter at YAML er parset til et objekt. Skjemaet er ikke automatisk koblet til GitHub Actions ennå.

## Fremtidig bruk
Agenter kan søke på metadata for ukesmenyer, filtrere oppskrifter og bruke `ingredients` for handlelister og porsjonsskalering. Skalering av krydder, salt, væske og steketid krever alltid kulinarisk vurdering.
