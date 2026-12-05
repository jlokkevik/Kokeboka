# Instruksjoner for agenter

Dette repositoryet er en personlig kokebok. Oppskriftene skrives på norsk.

## Filstruktur
- Hver oppskrift bor i `recipes/<slug>/`.
- `recipe.md` er **kun for mennesker**: ingen YAML front matter eller maskinmetadata øverst.
- `metadata.yaml` er for boter, søk, kategorisering, porsjonsskalering og handlelister.
- Bruk `templates/recipe.md` og `templates/metadata.yaml` når en ny oppskrift opprettes.
- Metadata valideres etter YAML-parsing mot `schemas/recipe.schema.json` (ingen automatisert kontroll satt opp ennå).

## Regler
- Bevar ingredienser, mengder, temperaturer, tider og fremgangsmåte ved redigering.
- Metadata bruker engelske nøkler og verdier med små bokstaver og bindestrek.
- Kategoriser på flere akser: `cuisine`, `meal_type`, `protein`, `categories` og `tags`. Ingen kjøkken- eller proteinmapper.
- Bruk `weekend` for helgemat og `everyday` for hverdagsmat.
- Tid i metadata oppgis i minutter, og ingrediensmengder bruker standardiserte enheter.
- `ingredients` i metadata og ingredienslisten i `recipe.md` må samsvare. Komponenter brukt internt i oppskriften (f.eks. 50 g fra en tilberedt paste) skal ikke telles dobbelt på handlelisten.
- `servings` angir voksenporsjoner.
- Marineringstid holdes utenfor aktiv tilberedningstid.
- Oppgi tydelig når ingredienser er valgfrie.
- Følg trygg tilberedning og oppbevaring. Ikke finn på kilder eller næringsinnhold.
- Hold menneskeversjonen enkel, med ingredienser og fremgangsmåte først.

## Fremtidig bruk
Agenter kan filtrere og lage ukesmenyer ut fra YAML og bruke ingrediensdata til handlelister. Porsjonsskalering av salt, krydder, væske og steketid krever vurdering.

## Vedlikehold av README

Når en oppskrift opprettes, endres eller slettes, skal `README.md` kontrolleres og oppdateres ved behov.

- README skal inneholde en alfabetisk oversikt over alle oppskrifter under `recipes/`.
- Hver oppskrift skal ha en direkte lenke til `recipe.md`.
- Vis en kort kategoribeskrivelse basert på metadata, for eksempel «Indisk · Kylling · Helgemat».
- Unngå duplikater og fjern lenker til oppskrifter som ikke lenger eksisterer.
- Behold øvrig dokumentasjon i README uendret.

## Personvern

Kokeboka er beregnet på offentlig tilgang. Oppskrifter, metadata og commit-meldinger skal derfor ikke inneholde personopplysninger, private familieopplysninger eller annen sensitiv informasjon.
