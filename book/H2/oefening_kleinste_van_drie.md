# Oefening: het kleinste van drie getallen

In deze eindopdracht bouw je het programma uit de eerdere onderdelen verder uit. Eerst voorspel je de uitvoer. Daarna zorg je dat het programma drie gehele getallen inleest. Ten slotte breid je de vertakking uit.

Je werkt verder in `KleinsteGetal.java`, met de klasse `KleinsteGetal`. Het doel is om **de kleinste van drie gehele getallen te printen**.

## Inhoud

1. [Deel 1: stel een invoer-uitvoertabel op](#deel-1-stel-een-invoer-uitvoertabel-op)
2. [Werk verder in je eigen programma](#werk-verder-in-je-eigen-programma)
3. [Deel 2: lees drie getallen in](#deel-2-lees-drie-getallen-in)
4. [Deel 3: breid de vertakking uit](#deel-3-breid-de-vertakking-uit)
5. [Bonus: print ook het op een na kleinste getal (optioneel)](#bonus-print-ook-het-op-een-na-kleinste-getal-optioneel)
6. [Afronden](#afronden)

## Deel 1: stel een invoer-uitvoertabel op

Voor je de code aanpast, voorspel je wat het programma straks met drie getallen moet printen. Vul alleen **Verwachte uitvoer** in. Schrijf de kleinste waarde op.

| `getal1` | `getal2` | `getal3` | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---:|---:|---:|---:|---:|:---:|
| 5 | 8 | 12 | | | |
| 8 | 5 | 12 | | | |
| 5 | 0 | -2 | | | |
| 5 | 5 | 12 | | | |
| 4 | 4 | 4 | | | |

Bespreek kort met je buur:

1. Welke waarde moet het programma printen als twee of drie getallen gelijk zijn?
2. Wat is de kleinste waarde als getallen negatief zijn of als er nul tussen staat?

**Bewaar deze tabel.** In deel 3 vul je de kolommen **Werkelijke uitvoer** en **Klopt het?** in.

## Werk verder in je eigen programma

Werk verder in je bestaande `KleinsteGetal.java`. **Heb je in de eerdere onderdelen al gebruikersinvoer toegevoegd? Behoud die.**

Heb je nog geen eigen versie? Gebruik dan het [beginprogramma in hoofdstuk2.md](hoofdstuk2.md). Laat een eventuele `package`-regel boven de code staan.

## Deel 2: lees drie getallen in

Zorg dat de gebruiker drie gehele getallen kan invoeren. Heb je al invoer voor `getal1` en `getal2`? Behoud die en voeg de invoer voor `getal3` toe. Werk je nog met vaste waarden? Gebruik dan de aanpak uit [het eerdere onderdeel](input.md#het-complete-programma).

> **Let op**: Gebruik één Scanner met de naam `scanner`. De variabelen moeten `getal1`, `getal2` en `getal3` heten. 

Voer het programma uit en controleer dat het om drie gehele getallen vraagt. Controleer ook met tijdelijke printregels of de drie getallen correct worden toegekend aan de variabelen.


## Deel 3: breid de vertakking uit

Pas de `if-else` zo aan dat het programma de kleinste van **alle drie** de ingevoerde getallen print.

- Denk na over welke vergelijkingen je nodig hebt.
- Gebruik `if-else`-vertakkingen. Je mag ze in elkaar zetten, zoals bij de [geneste vertakking](booleaans_basis.md#een-vertakking-binnen-een-vertakking).

### Test je programma

Gebruik dezelfde vijf rijen uit [je invoer-uitvoertabel](#deel-1-stel-een-invoer-uitvoertabel-op). Laat je voorspellingen staan.

Werk voor **elke** rij zo:

1. Start het programma opnieuw en voer de drie getallen in.
2. Noteer de geprinte eindwaarde bij **Werkelijke uitvoer**.
3. Vergelijk die met je verwachting en vul **Klopt het?** in.

### Gaat een test niet goed?

1. Vergelijk je verwachting met de werkelijke uitvoer. Controleer ook welke getallen je hebt ingevoerd.
2. Onderzoek welke vergelijkingen en takken jouw code bij die invoer gebruikt. **Gebruik tijdelijke printregels om waardes van variabelen of gekozen takken zichtbaar te maken.**
3. Zoek de oorzaak en pas je code aan.
4. Voer de mislukte test opnieuw uit. Komt de uitvoer nu overeen met je verwachting? Voer dan **alle vijf tests opnieuw uit**.

> **Let op:** Een wijziging kan een fout oplossen, maar ook een nieuwe fout veroorzaken bij een eerder geslaagde test.

## Bonus: print ook het op een na kleinste getal (optioneel)

Maak eerst de opdracht voor de kleinste waarde goed af. Wil je verder? Breid je programma dan uit zodat het naast de kleinste waarde ook de **op een na kleinste waarde** print.

**Dubbele waarden tellen mee.** Bij `2`, `2` en `7` is de kleinste waarde `2` en de op een na kleinste waarde ook `2`.

Gebruik de tabel hieronder voor de bonus. **Let op: in deze tabel noteer je de op een na kleinste waarde, niet de kleinste.**

Vul eerst alleen **Verwachte uitvoer** in. Pas daarna je code aan en test alle vijf rijen. Noteer de resultaten bij **Werkelijke uitvoer** en **Klopt het?**. Controleer bij elke test ook of het programma nog steeds de juiste kleinste waarde print.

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
- [ ] De uitvoer is ook correct bij gelijke waarden, negatieve waarden en nul.
- [ ] Je hebt alle vijf verplichte testgevallen uitgevoerd en de resultaten genoteerd.
- [ ] Je kunt uitleggen welke vergelijkingen en takken je programma gebruikt.
- [ ] Tijdelijke controleprints zijn verwijderd of in commentaar gezet.
- [ ] Als je de bonus hebt gemaakt, heb je je programma weer gecontroleerd aan de hand van het tabel.

Lever je `.java`-bestand in op itslearning.
