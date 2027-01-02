# Statenvertaling

Deze repository bevat de **Statenvertaling** met haar kanttekeningen als JSON: het Oude en
Nieuwe Testament en de apocriefe boeken, in de gangbare tekst (de Statenvertaling zoals de
meeste lezers haar kennen, vaak ‘de uitgave van 1888’ genoemd, in de spelling van na 1947).

Het is de tekst die de [OpenVertaling](https://openvertaling.nl) als basis gebruikt. Lezen kan
op [openvertaling.nl](https://openvertaling.nl), waar de Statenvertaling naast de OpenVertaling
staat. De OpenVertaling zelf staat in
[open-vertaling](https://github.com/code4missions/open-vertaling), de parafrase OpenWoord in
[open-vertaling-parafrase](https://github.com/code4missions/open-vertaling-parafrase).

## Getoetst en hersteld

De gangbare tekst is in de loop van de tijd vele malen opnieuw gezet en overgenomen, en bij
elke stap kon een woord wegvallen of veranderen. Daarom hebben wij haar niet zomaar
overgenomen:

- **De verzen.** Elk vers van het Oude en het Nieuwe Testament is woord voor woord naast de
  eerste druk van 1637 gelegd. Waar de twee uiteenlopen in betekenis, heeft de grondtekst
  beslist. Daarna is de hele tekst, met de apocriefe boeken, ook naast de verbeterde druk van
  1657 gelegd. Zo zijn nu ruim 1.300 verzen hersteld naar wat de Statenvertalers schreven.
- **De kanttekeningen.** Alle kanttekeningen zijn meer dan eens naast de druk van 1657 gelegd.
  Ruim 12.000 kanttekeningen zijn hersteld of aangevuld waar een woord, een getal, een
  verwijzing of een grondwoord afweek van de druk of ontbrak. In een steekproef van 3.000
  kanttekeningen hadden er daarna nog 21 een kleine afwijking (ook die zijn hersteld). Eén lezing
  ziet niet alles: reken op een tot twee op de honderd. Foutloos is de tekst dus niet.
- **De inhoudsopgaven en boekinleidingen.** De inhoudsopgave boven elk hoofdstuk en de
  inleiding vóór elk boek zijn die van de Statenvertalers, naar de druk van 1657: hun woorden
  en zinsbouw, in de spelling van de gangbare tekst. Kennelijke zetfouten van de druk zijn
  hersteld.
- **De waarschuwing bij de apocriefe boeken.** De Statenvertalers gaven de apocriefe boeken
  niet uit zonder hun *Waarschuwing aan de lezers*: deze boeken behoren niet tot de Heilige
  Schrift. Zij staat hier in haar geheel, naar de druk van 1657 in de spelling van de gangbare
  tekst, en hoort bij de apocriefe boeken te blijven voor wie ze overneemt.

Het herstel staat in de bewoording en de spelling van de gangbare tekst zelf. Niet alles is
nagelopen: leestekens volgen de gangbare tekst, behalve waar zij de zin verstoren. Hoe de toetsing is gedaan, en wat wij
niet hebben gedaan, staat op
[De Statenvertaling en haar uitgaven](https://openvertaling.nl/views/statenvertaling/statenvertaling.view.html).

Ziet u een plaats die niet klopt met de drukken? Meld het via
[openvertaling.nl](https://openvertaling.nl).

## Licentie

De Statenvertaling is in 1637 verschenen en is publiek domein. Onze eigen herstellingen
geven wij vrij onder **CC0 1.0**: wij maken er geen aanspraak op. Een bronvermelding
("Statenvertaling, getoetst door OpenVertaling, openvertaling.nl") stellen wij op prijs, maar
is niet verplicht.

## Wat staat waar

```
versie.json           het versienummer van deze export, met aantallen
boeken.json           de 82 boeken in volgorde, met aantal hoofdstukken en verzen
boeken/<slug>.json    één bestand per boek: de boekinleiding, en per hoofdstuk de inhoudsopgave
                      en de verzen met hun kanttekeningen
waarschuwing-apocriefen.json
                      de Waarschuwing aan de lezers van de apocriefe boeken: `title` en
                      `paragraphs` (de alinea's; de indeling in alinea's is van de redactie)
```

De `slug` is de naam van het boek in kleine letters zonder spaties: `genesis`, `1samuel`,
`johannes`, `openbaring`. `boeken.json` geeft ze allemaal. `testament` is `OT`, `NT` of `AP`
(de apocriefe boeken).

In `versie.json` staan `version` (het versienummer) en de aantallen boeken, hoofdstukken,
verzen en kanttekeningen. Het versienummer gaat omhoog als de tekst wijzigt.

### Een boek: `boeken/<slug>.json`

```json
{
    "book": { "slug": "johannes", "name": "Johannes", "fullTitle": "Het heilig Evangelium, naar [de beschrijving van] Johannes", "testament": "NT", "order": 59 },
    "intro": "Dit Evangelie is mede van denzelfden inhoud met de voorgaande: …",
    "chapters": [
        {
            "chapter": 3,
            "summary": "1 Christus onderwijst Nicodemus van de noodzakelijkheid en manier der wedergeboorte. …",
            "verses": [
                {
                    "verse": 16,
                    "text": "Want alzo lief heeft God de wereld gehad, …",
                    "notes": [
                        { "marker": "o", "kind": "crossref", "text": "Rom. 5:8; Rom. 8:31; 1 Joh. 4:9. Romeinen 5:8: …" },
                        { "marker": "29", "kind": "explanatory", "text": "29 de wereld gehad: Dat is, …" }
                    ]
                }
            ]
        }
    ]
}
```

- `fullTitle` is de volledige titel van het boek naar de druk van 1657, in de spelling van de
  gangbare tekst. Kanttekeningen bij de titel staan bij het eerste vers en beginnen met "Bij den
  titel, …"; hun `marker` is `*`, `†` of `‡`.
- `superscription` is het opschrift boven het hoofdstuk. Het komt alleen voor bij Baruch 6 (de brief
  van Jeremia); bij de andere hoofdstukken ontbreekt het veld.
- `intro` is de boekinleiding van de Statenvertalers; de alinea's zijn gescheiden door een lege
  regel. `null` bij de apocriefe boeken, die in de druk geen eigen inleiding hebben.
- `summary` is de inhoudsopgave boven het hoofdstuk; de getallen erin verwijzen naar de verzen.
  `null` bij zes boeken van één hoofdstuk, waar de druk er geen bij het hoofdstuk heeft.
- `text` is het vers in de gangbare tekst.
- `notes` zijn de kanttekeningen bij het vers, in de volgorde van de tekst. `marker` is het
  teken in de kantlijn: een cijfer bij een uitleg (`kind`: `explanatory`), een letter bij een
  verwijzing (`kind`: `crossref`).
- Een uitleg begint meestal met het trefwoord uit het vers, gevolgd door een dubbele punt. Achter de
  kanttekening staan de aangehaalde verzen voluit, elk voorafgegaan door de plaats.
