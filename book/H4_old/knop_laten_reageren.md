# Een knop laten reageren

Je interface staat klaar. Nu laat je de knop de ingevoerde start- en doelpositie lezen en tonen.

## Inhoud

1. Knopcode toevoegen
2. Invoer lezen met getText
3. Uitvoer tonen met setText
4. Voorspel en test
5. Pas de code aan
6. Onthouden

## Knopcode toevoegen

Ga in WindowBuilder naar Design en dubbelklik op `btnControleer`. Bij een JButton maakt WindowBuilder normaal een **actionPerformed**-handler aan, of brengt je naar een bestaande handler.

Een **handler** is de code die op een gebeurtenis reageert. In ons geval reageert die op de knopklik.

Met de invoer-uitvoerregels erbij ziet de structuur er zo uit:

```java
btnControleer.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        String start = txtStart.getText();
        String doel = txtDoel.getText();

        txtOutput.setText("Van " + start + " naar " + doel);
    }
});
```

Je eigen instructies komen **binnen `actionPerformed`**, tussen de bijbehorende accolades. Je hoeft de buitenste structuur nog niet zelf te kunnen schrijven.

WindowBuilder voegt de benodigde imports meestal toe. Als ze ontbreken, gebruik dan de importfunctie van Eclipse voor `ActionListener` en `ActionEvent` uit `java.awt.event`.

> **Let op:** bestaat de handler al? Pas die aan. Voeg niet voor dezelfde taak een tweede listener toe.

## Invoer lezen met getText

Gebruik deze code binnen `actionPerformed`:

```java
String start = txtStart.getText();
String doel = txtDoel.getText();
```

Met `txtStart.getText()` roep je een methode van het tekstveld aan. De methode geeft de huidige tekst terug. Die tekst wordt opgeslagen in `start`.

`getText()` geeft altijd een **String** terug. Als de gebruiker `12` typt, krijg je dus tekst met de inhoud `"12"`, niet automatisch een `int`. In een volgende les leer je zulke invoer omzetten naar een getal.

De variabelen `start` en `doel` zijn lokale variabelen van de knopmethode. Ze krijgen bij iedere klik opnieuw een waarde op basis van de huidige veldinhoud.

## Uitvoer tonen met setText

Voeg deze regel onder de invoerregels toe:

```java
txtOutput.setText("Van " + start + " naar " + doel);
```

Met `+` plak je tekst en variabelen aan elkaar. Dat heb je ook gebruikt bij `println`.

`setText(...)` plaatst de meegegeven tekst in het veld. De bestaande tekst wordt **vervangen**, niet aangevuld.

Dit is de volledige inhoud van de knopmethode voor onze eerste versie:

```java
String start = txtStart.getText();
String doel = txtDoel.getText();

txtOutput.setText("Van " + start + " naar " + doel);
```

### Ophalen of instellen?

| Aanroep | Wat doet de methode? |
|---|---|
| `txtStart.getText()` | Haalt tekst uit het startveld op. |
| `txtOutput.setText("Hallo")` | Zet de tekst `Hallo` in het uitvoerveld. |

Ook een `JLabel` heeft `setText(...)`. Later kun je daarmee bijvoorbeeld een kostenlabel aanpassen.

## Voorspel en test

Gebruik de onderstaande testtabel. Vul eerst **Verwachte uitvoer** in. Sla daarna op, voer uit en klik voor iedere rij op de knop.

| Start | Doel | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---|---|---|---|---|
| `a2` | `a3` | | | |
| `c5` | `h5` | | | |
| `d4` | `d4` | | | |

### Test ook de volgorde

1. Voer `a2` en `a3` in en klik.
2. Verander het doelvak in `h2`.
3. Kijk naar de uitvoer voordat je opnieuw klikt.
4. Klik opnieuw.

Beantwoord:

- wanneer verandert de uitvoer?
- welke waarde krijgt `doel` bij de tweede klik?
- waarom hoef je het programma niet opnieuw te starten?

### Als iets niet werkt

- **Geen reactie:** staat je code in de handler van de juiste knop?
- **Tekst in de Console:** gebruik je nog `System.out.println` in plaats van `setText`?
- **Een componentnaam wordt niet herkend:** controleer de spelling en de fields.
- **Dezelfde uitvoer bij nieuwe invoer:** lees je de invoer binnen de klikmethode opnieuw?

## Pas de code aan

Laat de twee invoerregels staan. Verander alleen de uitvoerregel, zodat bij `a2` en `a3` dit verschijnt:

```text
Start: a2 | Doel: a3
```

Voorspel de uitvoer en test daarna opnieuw met alle drie de rijen.

Zet na het testen de oorspronkelijke uitvoerregel terug, zodat je verder kunt bouwen aan dezelfde app.

## Onthouden

- `getText()` haalt de huidige tekst op en geeft een `String` terug.
- `setText(...)` vervangt de tekst van een tekstveld of label.
- De instructies voor een klik staan binnen `actionPerformed`.
- De knopcode wordt bij iedere klik opnieuw uitgevoerd.
- Invoer lezen, verwerken en uitvoer tonen blijven drie afzonderlijke stappen.

**Basisdoel bereikt:** je hebt een werkende interface met invoer en uitvoer. Ga verder met [Schaakcoördinaten omzetten](schaakcoordinaten.md) wanneer je docent dat aangeeft.
````