# Opdracht: bouw een rekenmachine

In deze opdracht bouw je stap voor stap een eenvoudige rekenmachine. Eerst laat je de gebruiker twee operanden en een operator invoeren. Daarna breid je de berekening uit en test je of de rekenmachine goed reageert op verschillende operators.

Je werkt in `Rekenmachine.java`, met de klasse `Rekenmachine`. Gebruik voor de waarden de namen `getal1`, `getal2` en `operator`, zodat ze passen bij de codefragmenten in deze opdracht.

## Inhoud

1. [Deel 1: lees de invoer en tel op](#deel-1-lees-de-invoer-en-tel-op)
2. [Deel 2: breid de rekenmachine uit](#deel-2-breid-de-rekenmachine-uit)
3. [Afronden](#afronden)

## Deel 1: lees de invoer en tel op

Zorg dat je programma de gebruiker vraagt om twee operanden en een operator. Bedenk zelf welke type deze variabelen moeten zijn.

Zo kan de interactie eruitzien:

```text
Wat is het eerste operand? 1
Wat is het tweede operand? 10
Wat is de operator? +
11
```

Maak in dit deel een eerste versie die de twee operanden optelt. Voer voorlopig steeds `+` in. De invoer van de operator gebruik je in deel 2 om te bepalen welke berekening wordt uitgevoerd.

Voor het inlezen van de invoer kun je terugkijken naar de stof van vorige week. Daar zie je verschillende methodes om invoer te lezen.

| `getal1` | `getal2` | `operator` | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---:|---:|:---:|---:|---:|:---:|
| 1 | 10 | `+` | 11 | | |
| 5 | 7 | `+` | 12 | | |

Voer beide tests uit. Noteer de werkelijke uitvoer en controleer of die overeenkomt met je verwachting.

## Deel 2: breid de rekenmachine uit

Je hebt nu een programma dat de invoer leest en optelt. Vervang de vaste optelling door deze vertakking. Het fragment hoort na het inlezen van `getal1`, `getal2` en `operator` in je programma:

```java
if (operator.equals("+")) {
    System.out.print(getal1 + getal2);
} else {
    System.out.print(getal1 - getal2);
}
```

### Eerst proberen en onderzoeken

Voorspel wat het programma zal printen bij elke rij in de tabel. Voer daarna de tests uit met het codefragment zoals het er nu staat. Noteer de werkelijke uitvoer.

| `getal1` | `getal2` | `operator` | Verwachte uitvoer | Werkelijke uitvoer | Klopt het? |
|---:|---:|:---:|---:|---:|:---:|
| 12 | 3 | `+` | 15 | | |
| 12 | 3 | `-` | 9 | | |
| 12 | 3 | `*` | 36 | | |
| 12 | 3 | `/` | 4 | | |
| 12 | 3 | `?` | Melding dat de operator niet wordt ondersteund | | |

Beantwoord voordat je de code aanpast:

1. Wat print het programma bij `*`, `/` en `?`?
2. Is dat de berekening of reactie die je verwacht?
3. Wat doet de `else` precies? Wordt daar gecontroleerd of de operator `-` is?

> **Let op:** vergelijk strings in Java met `.equals()`. Gebruik dus `operator.equals("+")`, niet `operator == "+"`.

### Breid de vertakking uit

Pas de vertakking aan, zodat de rekenmachine de volgende bewerkingen uitvoert:

- `+` telt de operanden op;
- `-` trekt `getal2` af van `getal1`;
- `*` vermenigvuldigt de operanden;
- `/` deelt `getal1` door `getal2`.

Zorg ook voor een duidelijke melding als de gebruiker een andere operator invoert.

Voer na je aanpassing alle vijf tests opnieuw uit. Laat je voorspellingen staan en vul de kolommen **Werkelijke uitvoer** en **Klopt het?** in.

Werkt je programma ook voor decimale getallen?

### Gaat een test niet goed?

1. Controleer of je de juiste waarden en operator hebt ingevoerd.
2. Bekijk welke voorwaarde bij die invoer waar is.
3. Gebruik eventueel tijdelijk een printregel om te zien welke tak wordt uitgevoerd.
4. Pas je code aan en herhaal de mislukte test.
5. Voer daarna alle vijf tests opnieuw uit: een aanpassing kan ook een eerdere test beinvloeden.

## Afronden

Controleer voor je inlevert:

- [ ] Het bestand en de klasse heten `Rekenmachine.java` en `Rekenmachine`.
- [ ] Het programma leest twee getallen en een operator.
- [ ] `+`, `-`, `*` en `/` voeren de juiste berekening uit.
- [ ] Bij een niet-ondersteunde operator verschijnt een duidelijke melding.
- [ ] Je hebt alle vijf tests uitgevoerd en de resultaten genoteerd.
- [ ] Je gebruikt `.equals()` om de ingevoerde operator te vergelijken.
- [ ] Je kunt uitleggen waarom een losse `else` ook wordt uitgevoerd als de operator niet `+` is.
- [ ] Je kunt uitleggen welke tak bij een test wordt uitgevoerd.
- [ ] Tijdelijke controleprints zijn verwijderd of in commentaar gezet.

Lever je `Rekenmachine.java` in op itslearning.