# Van console naar interface

Bij de eerdere opdrachten gebruikte je de Console. Nu krijgt je programma een venster waarin de gebruiker kan typen en op een knop kan klikken.

**Je programma leest nog steeds invoer, verwerkt die en toont uitvoer. Dat gebeurt nu via een venster in plaats van de Console.**

## Inhoud

1. Een programma met een interface
2. Invoer, verwerking en uitvoer
3. Wat gebeurt er bij een klik?
4. Van consolecode naar knopcode
5. Twee apps maken
6. Onthouden

## Een programma met een interface

Een interface is het deel van een programma waarmee de gebruiker invoer geeft, acties start en uitvoer bekijkt. Tot nu toe gebruikte je daarvoor de console. Je typte invoer en kreeg uitvoer als tekst te zien. Nu ga je werken met een grafische interface (GUI), met bijvoorbeeld vensters, tekstvelden en knoppen.

| Onderdeel | Functie |
| --- | --- |
| Venster | Bevat de onderdelen van de interface. |
| Label | Toont tekst, bijvoorbeeld `Typ je naam in:` naast een invoerveld. |
| Invoerveld | Hier typt de gebruiker gegevens, bijvoorbeeld een naam. |
| Knop | Start een actie wanneer de gebruiker erop klikt. |
| Uitvoerveld | Toont het resultaat van een actie, bijvoorbeeld een ingevoerde naam of een berekend bedrag. |

We maken de interfaces met **WindowBuilder** in Eclipse. In het tabblad **Design** plaats je componenten. WindowBuilder maakt daar dan automatisch Java-code voor.


## Invoer, verwerking en uitvoer

Ook een programma met een venster kun je als een black box bekijken. Je beschrijft wat erin gaat en wat eruit moet komen, zonder eerst naar de code te kijken.

Kijk bijvoorbeeld naar de [NAWapp](nawapp.md). Bij deze app verzamel je de naam, adres en woonplaats en toon je deze overzicht. Er zijn hier drie stappen:

- **Invoer:** de gebruiker vult de drie tekstvelden in.
- **Verwerking:** het programma combineert de teksten tot een overzicht.
- **Uitvoer:** het overzicht verschijnt in de app.

De berekeningen en keuzes die je eerder hebt geleerd, werken nog steeds hetzelfde. Alleen de manier waarop je invoer leest en uitvoer toont, verandert.

## Wat gebeurt er bij een klik?

Een klik is een **gebeurtenis**, ook wel een *event*. Aan een knop kun je code koppelen die op deze gebeurtenis reageert. Die code noemen we een **event-handler**.

In de apps van dit hoofdstuk gebeurt bij iedere klik het volgende:

1. Lees de huidige inhoud van de invoervelden.
2. Verwerk die waarden.
3. Toon het resultaat in het uitvoerveld.

De knopcode wordt niet vanzelf uitgevoerd bij het typen in de tekstveld. Het wordt uitgevoerd wanneer de gebruiker op de knop klikt.

Andere apps kunnen wel op typen reageren. Denk aan zoeksuggesties die verschijnen terwijl je een zoekterm invoert. Een programmeur heeft dan ook code gekoppeld aan de gebeurtenis "veranderingen in de invoerveld".


## Van consolecode naar knopcode

In een consoleprogramma gebruikte je bijvoorbeeld:

```java
String naam = scanner.nextLine();
System.out.println(naam);
```

Hierbij is `scanner` de Scanner die je eerder hebt aangemaakt.

In een interface lees en toon je tekst bijvoorbeeld zo:

```java
String naam = invoerVeld.getText();
uitvoerVeld.setText(naam);
```

| Console | Interface |
|---|---|
| `scanner.nextLine()` leest een regel invoer. | `invoerVeld.getText()` leest de huidige veldinhoud. |
| `System.out.println(...)` schrijft naar de Console. | `uitvoerVeld.setText(...)` schrijft naar het uitvoerveld. |
| Je zette je instructies in `main`. | De instructies voor de klik komen in de event-handler van de knop. |

`getText()` geeft de inhoud van een tekstveld terug als een `String`. Met `setText(...)` vervang je de tekst in een veld.

De methode `main` verdwijnt niet. In een GUI-programma zorgt die meestal voor het starten van het venster. WindowBuilder maakt deze startcode voor je bij het aanmaken van de bestand.


## Onthouden

- Een interface is het bedienbare deel van je programma.
- Invoer, verwerking en uitvoer blijven de basis.
- Een klik op een knop is een gebeurtenis.
- De event-handler bepaalt wat de app bij die klik doet.
- `getText()` leest tekst en `setText(...)` stelt tekst in.
- Een ontworpen interface doet nog niet vanzelf wat je wilt.

Ga verder met [Opdracht: De verplaatsApp](verplaatsapp.md).