# Oefening: het kleinste van drie getallen

In deze eindopdracht bouw je het programma uit de eerdere onderdelen verder uit. Eerst voorspel je de uitvoer. Daarna zorg je dat het programma drie gehele getallen inleest. Ten slotte breid je de vertakking uit.

Je werkt verder in `KleinsteGetal.java`, met de klasse `KleinsteGetal`. Het doel is om **de kleinste van drie gehele getallen een keer te printen**.

## Inhoud

1. [Deel 1: stel een invoer-uitvoertabel op](#deel-1-stel-een-invoer-uitvoertabel-op)
2. [Werk verder in je eigen programma](#werk-verder-in-je-eigen-programma)
3. [Deel 2: lees drie getallen in](#deel-2-lees-drie-getallen-in)
4. [Deel 3: breid de vertakking uit](#deel-3-breid-de-vertakking-uit)
5. [Bonus: print ook het op één na kleinste getal (optioneel)](#bonus-print-ook-het-op-één-na-kleinste-getal-optioneel)
6. [Afronden](#afronden)

## Deel 1: stel een invoer-uitvoertabel op

Voor je de code aanpast, voorspel je wat het programma moet printen. Vul alleen **Verwachte uitvoer** in. Schrijf de kleinste waarde op, zonder extra tekst.

| `getal1` | `getal2` | `getal3` | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---:|---:|---:|---:|---:|:---:|
| 5 | 8 | 12 | | | |
| 8 | 5 | 12 | | | |
| 5 | 0 | -2 | | | |
| 5 | 5 | 12 | | | |
| 4 | 4 | 4 | | | |

Bespreek kort met je buur:

1. Wat gebeurt er als twee of drie getallen gelijk zijn?
2. Wat is de kleinste waarde als getallen negatief zijn of als er nul tussen staat?

**Bewaar deze tabel.** In deel 3 vul je de kolommen **"Werkelijke uitvoer"** en **"Klopt het?"** in.

## Werk verder in je eigen programma

Werk verder in je bestaande `KleinsteGetal.java`. **Heb je in de eerdere onderdelen al gebruikersinvoer toegevoegd? Behoud die.**

Heb je nog geen eigen versie? Gebruik dan het [beginprogramma in hoofdstuk2.md](hoofdstuk2.md). Laat een eventuele `package`-regel boven de code staan.


## Deel 2: lees drie getallen in

Zorg dat de gebruiker drie gehele getallen kan invoeren. Heb je al invoer voor `getal1` en `getal2`? Behoud die en voeg de invoer voor `getal3` toe. Werk je nog met vaste waarden? Gebruik dan de aanpak uit [input.md](input.md#het-complete-programma).

**De variabelen moeten `getal1`, `getal2` en `getal3` heten.** Voer het programma uit en controleer dat het om drie gehele getallen vraagt.

> **Dit is een tussenstap:** `getal3` wordt al ingelezen, maar als je de vertakking nog niet hebt uitgebreid, vergelijkt die alleen `getal1` en `getal2`. Het is dus normaal dat de uitkomst dan alleen afhangt van de eerste twee getallen.

## Deel 3: breid de vertakking uit

Pas de `if-else` zo aan dat het programma de kleinste van **alle drie** de ingevoerde getallen print.

- Denk na over welke vergelijkingen je nodig hebt.
- Gebruik `if-else`-vertakkingen. Je mag ze in elkaar zetten, zoals bij de [geneste vertakking](booleaans_basis.md#een-vertakking-binnen-een-vertakking).
- Houd rekening met gelijke waarden. 


### Test je programma

Gebruik dezelfde vijf rijen uit [je invoer-uitvoertabel](#deel-1-stel-een-invoer-uitvoertabel-op). 

Werk voor **elke** rij zo:

1. Start het programma en voer de drie getallen in.
2. Noteer de geprinte eindwaarde bij **Werkelijke uitvoer**.
3. Vergelijk die met je verwachting en vul **Klopt het?** in.

### Gaat een test niet goed?

1. Vergelijk je verwachting met de werkelijke uitvoer. Controleer ook welke getallen je hebt ingevoerd.
2. Onderzoek welke vergelijkingen en takken jouw code bij die invoer gebruikt. **Gebruik tijdelijke printregel om een waarde of gekozen tak zichtbaar te maken.**
3. Pas je code aan.
4. Komt de werkelijke uitvoer nu overeen met je verwachting? Test dan eerdere testen. Een wijziging kan een fout oplossen, maar ook een nieuwe fout veroorzaken bij een eerder geslaagde test.

## Bonus: print ook het op één na kleinste getal (optioneel)

Maak eerst de opdracht voor de kleinste waarde goed af. Breid daarna, je programma uit zodat het naast de kleinste waarde ook de **op een na kleinste waarde** print.

**Dubbele waarden tellen mee.** Bij `2`, `2` en `7` is de kleinste waarde `2` en de op een na kleinste waarde ook `2`.

We maken weer een invoer-uitvoer tabel om onze programma te testen. **Let op** we verwachten nu niet de kleinste getal, maar de op een na kleinste getal.

| `getal1` | `getal2` | `getal3` | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---:|---:|---:|---:|---:|:---:|
| 5 | 8 | 12 | | | |
| 8 | 5 | 12 | | | |
| 5 | 0 | -2 | | | |
| 5 | 5 | 12 | | | |
| 4 | 4 | 4 | | | |


Lukt de bonus niet? Zorg dan dat je versie voor alleen de kleinste waarde goed blijft werken.

## Afronden

Controleer voor je inlevert:

- [ ] De klasse en het bestand heten `KleinsteGetal` en `KleinsteGetal.java`.
- [ ] Het programma leest drie gehele getallen in met één Scanner, met de naam `scanner`.
- [ ] De variabelen heten `getal1`, `getal2` en `getal3`.
- [ ] De vertakkingen bepalen de kleinste van alle drie de getallen en printen die een keer.
- [ ] De uitvoer is ook correct bij gelijke waarden, negatieve waarden en wanneer een of meer getallen nul zijn.
- [ ] Je hebt alle vijf verplichte testgevallen uitgevoerd en de resultaten genoteerd.
- [ ] Je kunt uitleggen welke vergelijkingen en takken je programma gebruikt.
- [ ] Tijdelijke controleprints zijn verwijderd of **gecomment**.
- [ ] Als je de bonus hebt gemaakt, heb je gecontroleerd of het werkt aan de hand van de testgevallen

Lever je `.java`-bestand in op itslearning.
