# Opdracht: De NAWApp

In de verplaatsApp las je een invoerveld uit. Nu lees je drie invoervelden: **naam, adres en woonplaats**.

Je combineert de teksten en toont ze onder elkaar. De manier waarop de knop werkt, blijft hetzelfde: invoer lezen, verwerken en uitvoer tonen.

NAW staat voor **Naam, Adres en Woonplaats**.

## Inhoud

1. Wat ga je leren?
2. Maak de app met de PDF
3. Begrijp de nieuwe onderdelen
4. Test en pas de uitvoer aan
5. Afronden

## Wat ga je leren?

Na deze opdracht kun je:

- labels bij invoervelden plaatsen.
- meerdere invoervelden uitlezen.
- teksten samenvoegen met `+`.
- regelovergangen toevoegen met `\n`.
- meerdere regels tonen in een `JTextArea`.

Je gebruikt deze componentnamen:

| Component | Variabelenaam |
|---|---|
| Label bij naam | `naamLabel` |
| Invoerveld voor naam | `naamVeld` |
| Label bij adres | `adresLabel` |
| Invoerveld voor adres | `adresVeld` |
| Label bij woonplaats | `woonplaatsLabel` |
| Invoerveld voor woonplaats | `woonplaatsVeld` |
| Uitvoer met meerdere regels | `uitvoerArea` |
| Knop | `okButton` |


## Maak de app met de PDF

Doorloop de stappen in de onderstaande PDF. Gebruik de [verplaatsApp](verplaatsapp.md) als afkijkplek als je niet meer weet hoe je een project of JFrame aanmaakt.

Werk opnieuw eerst aan de interface en voeg daarna de knopcode toe.


```{raw} html
<iframe src="../bestanden/Java2-NAWApp.pdf" width="100%" height="700px"></iframe>
```

## Begrijp de nieuwe onderdelen

### Labels bij de invoervelden

Een label toont vaste tekst, zoals `Typ je naam in:`. Zo weet de gebruiker wat in het bijbehorende veld hoort.

De tekst die de gebruiker zelf invult, staat in het tekstveld ernaast.

### Meerdere invoervelden uitlezen

In plaats van een tekst lees je nu drie teksten:

```java
String naam = naamVeld.getText();
String adres = adresVeld.getText();
String woonplaats = woonplaatsVeld.getText();
```

Iedere tekst wordt opgeslagen in een eigen variabele. Dit is dezelfde aanpak als bij de verplaatsApp, maar dan drie keer.

### Teksten combineren

Met `+` voeg je de waarden samen:

```java
String uitvoer = naam + "\n" + adres + "\n" + woonplaats;
```

`\n` is een **regelovergang**: de tekst daarna gaat verder op een nieuwe regel. Het is geen tekst die als backslash en letter `n` op het scherm verschijnt.

### Meerdere regels tonen

Een `JTextField` bevat een regel tekst. Voor dit overzicht gebruik je een `JTextArea`.

Ook deze component heeft de methode `setText(...)`:

```java
uitvoerArea.setText(uitvoer);
```

Je hebt dus een andere uitvoercomponent, maar stelt de inhoud op dezelfde manier in, namelijk met de methode `.setText()`.


### Onderzoek de regelovergang

Vervang tijdelijk beide `"\n"` stukjes door `" "`.

1. Voorspel hoe de uitvoer verandert.
2. Test de app.
3. Leg uit waarom dat gebeurt.
4. Zet de regelovergangen terug.

### Zelfstandig aanpassen

Pas de uitvoer aan zodat bij dezelfde invoer dit verschijnt:

```text
Naam: Sam
Adres: Schoolstraat 12
Woonplaats: Amsterdam
```

Verander hiervoor de manier waarop je `uitvoer` samenstelt. De invoerregels en de aanroep van `setText(...)` kunnen hetzelfde blijven.

Voorspel de uitvoer en test opnieuw met andere gegevens.

## Afronden

- [ ] Bij elk invoerveld staat een duidelijk label.
- [ ] Mijn knop leest de drie invoervelden opnieuw uit.
- [ ] De drie waarden verschijnen onder elkaar.
- [ ] De invoervelden worden na de klik leeggemaakt.
- [ ] Mijn aangepaste uitvoer bevat `Naam:`, `Adres:` en `Woonplaats:`.
- [ ] Ik heb verschillende invoerwaarden en een tweede klik zonder nieuwe invoer getest.
- [ ] Ik kan uitleggen wat `\n` doet.
- [ ] Ik kan uitleggen wat hetzelfde is gebleven ten opzichte van de verplaatsApp.

Laat je resultaat zien aan je docent. Lever daarna je .java bestand in op Itslearning.