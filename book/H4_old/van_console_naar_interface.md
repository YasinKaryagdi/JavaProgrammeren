# Van console naar interface

Bij de eerdere opdrachten gebruikte je de Console. Nu krijgt je programma een venster waarin de gebruiker kan typen en op een knop kan klikken.

De **invoer, verwerking en uitvoer** blijven bestaan. Alleen de manier waarop ze voorkomen verandert.

## Inhoud

1. Een programma met een interface
2. Bekijk het programma als black box
3. Wat gebeurt er bij een klik?
4. Van consolecode naar knopcode
5. Onthouden

## Een programma met een interface

Een **interface** is het deel van een programma waarmee de gebruiker het bedient. Een grafische interface, of **GUI**, gebruikt bijvoorbeeld vensters, tekstvelden en knoppen.

Onze SchaakzetChecker krijgt deze onderdelen:

| Onderdeel | Functie |
|---|---|
| Venster | Bevat de interface. |
| Label | Toont vaste tekst, bijvoorbeeld `Type hier je startvak` naast een invoerveld. |
| Invoerveld | Hier typt de gebruiker een waarde. |
| Knop | Hiermee vraagt de gebruiker het programma iets te doen. |
| Uitvoerveld | Hier toont het programma het resultaat. |

De gebruiker voert een startvak en een doelvak in de invoervelden, bijvoorbeeld `a2` en `a3`.

In de eerste versie verschijnt na een klik het volgende in de uitvoerveld:

```text
Van a2 naar a3
```

## Bekijk het programma als black box

Je docent laat een werkende eerste versie zien. Heb je die nog niet? Voorspel dan eerst het gedrag uit de beschrijving hierboven.

- **Invoer:** de tekst in het startveld en het doelveld.
- **Verwerking:** de twee waarden combineren tot een melding.
- **Uitvoer:** de melding in het uitvoerveld.

Voorspel wat er in het uitvoerveld staat na iedere stap. De app begint met de tekst `Voer een startvak en een doelvak in.`

| Stap | Actie | Verwachte tekst in het uitvoerveld | Werkelijke tekst |
|---|---|---|---|
| 1 | Typ `a2` en `a3`, maar klik nog niet. | | |
| 2 | Klik op `Controleer`. | | |
| 3 | Verander het doelvak in `h2`, maar klik nog niet. | | |
| 4 | Klik opnieuw op `Controleer`. | | |

Bekijk daarna het werkende programma en controleer je voorspellingen.

### Denk na

1. Welke actie zorgt ervoor dat de uitvoer verandert?
2. Waarom verandert de uitvoer niet meteen als je het doelvak aanpast?
3. Moet je deze app opnieuw starten om een andere invoer te gebruiken?

## Wat gebeurt er bij een klik?

Een klik is een **gebeurtenis**, ook wel een *event*. Aan de knop koppelen we code die op die gebeurtenis reageert.

In onze app gebeurt bij iedere klik hetzelfde:

1. Lees de huidige inhoud van de invoervelden.
2. Verwerk die waarden.
3. Plaats het resultaat in het uitvoerveld.

De code voor deze taak wordt dus **niet vanzelf uitgevoerd bij het typen**. Ze wordt uitgevoerd wanneer de gebruiker op de knop klikt.

Andere apps kunnen wel op typen reageren, bijvoorbeeld wanneer je .... Een programmeur heeft in zo'n geval aan deze gebeurtenis (...) code gekoppeld.

## Van consolecode naar knopcode

In een consoleprogramma gebruikte je bijvoorbeeld:

```java
String start = scanner.nextLine();
System.out.println(start);
```

Hierbij is `scanner` de Scanner die je eerder hebt aangemaakt.

In onze interface gebruik je:

```java
String start = txtStart.getText();
txtOutput.setText(start);
```

| Console | Interface |
|---|---|
| `scanner.nextLine()` leest een regel invoer. | `txtStart.getText()` leest de huidige veldinhoud. |
| `System.out.println(...)` schrijft naar de Console. | `txtOutput.setText(...)` schrijft naar het uitvoerveld. |
| Je zette je instructies in `main`. | De instructies voor de klik komen in de knopcode. |

De methode `main` verdwijnt niet. In een GUI-programma zorgt die meestal voor het starten van het venster. WindowBuilder kan deze startcode voor je maken.

Vergelijkingen en berekeningen werken nog steeds zoals je gewend bent. De inhoud van de invoervelden moet je eerst ophalen voordat je ermee werkt.

## Onthouden

- Een interface is het bedienbare deel van je programma.
- Je kunt ook een GUI-programma bekijken als invoer, verwerking en uitvoer.
- Een knopklik is een gebeurtenis.
- De knopcode leest bij iedere klik de huidige invoer opnieuw.
- Het venster blijft open, zodat je verschillende invoerwaarden kunt proberen.

Ga verder met [Een interface maken](interface_maken.md).