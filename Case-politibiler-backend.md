# Case: Politibiler Backend

I denne oppgaven skal du utvikle et backend-system som administrerer politibiler for operasjonssentralen. Du kan velge helt fritt hvilket språk og rammeverk du vil bruke, men vi anbefaler at du koder i enten Java, Kotlin, C# eller Go. Løsningen bør bruke et byggverktøy og inneholde tester. Systemet skal eksponeres som et web-API, slik at det kan snakke med en fiktiv frontend.

*Oppgaven har ingen fasit og brukes kun i vår dialog sammen i det tekniske intervjuet. Det er lov å gjøre antagelser, men forklar disse i en readme-fil.*

## Oppgaven
Du skal implementere et web-API som kan tilby følgende funksjonalitet:

- Hente informasjon om en bestemt politibil, inkludert merke, modell, år, registreringsnummer og nåværende status (tilgjengelig, i bruk, under vedlikehold).


- Hente en oversikt over alle biler med statusen “*Tilgjengelig*”. Dataene skal alltid være sortert etter bilenes ID i stigende rekkefølge.


- Tildele oppdrag til politibiler (patruljering, nødssituasjoner, spesielle operasjoner, osv.) og oppdatere deres status.

Løsningen din må være i stand til å hente dummy-data direkte fra følgende API: *** Lenke *** 
<!-- https://api.politiet.no/case/politibiler -->

Endepunktet støtter kun GET og returnerer dataene i tilfeldig rekkefølge. Hvert objekt i JSON-arrayen beskriver en bil og dens nåværende status, f.eks.:
```json
[
	{
    	"id": "1",
    	"merke": "Ford",
    	"modell": "Focus",
    	"årsmodell": 2018,
    	"regNr": "DR 96669",
    	"status": "På vei til hendelse",
    	"oppdrag": "Trafikkulykke"
    	},
    	...
]
```

## Innlevering:
Oppgaven leverer du som en lenke til et privat repository med en readme-fil som forteller litt om arbeidsprosessen og forklarer hvordan løsningen din kan kjøres. Du leverer løsningen din til avtalte personer ved å legge dem til som «Collaborators» enten på Github eller Gitlab.