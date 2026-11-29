# Invoer via de Console

In [het vorige onderdeel](blackbox.md) gaf je `getal1` en `getal2` vaste waarden in de code. Om andere getallen te testen, moest je die waarden aanpassen en het programma opnieuw uitvoeren.

Nu laat je de **gebruiker** tijdens het uitvoeren twee getallen typen. Met Java’s `Scanner` lees je die invoer en sla je de getallen op in variabelen.

Het doel blijft hetzelfde: **print de kleinste van twee gehele getallen**. Alleen de manier waarop het programma de getallen krijgt, verandert.

## Inhoud

1. [Van vaste waarden naar gebruikersinvoer](#van-vaste-waarden-naar-gebruikersinvoer)
2. [Het complete programma](#het-complete-programma)
3. [Wat gebeurt er in de code?](#wat-gebeurt-er-in-de-code)
4. [Test opnieuw](#test-opnieuw)
5. [Zelf aanpassen](#zelf-aanpassen)
6. [Onthouden](#onthouden)
7. [Let op bij invoer](#let-op-bij-invoer)
8. [Andere Scanner-methodes](#andere-scanner-methodes)

## Van vaste waarden naar gebruikersinvoer

Deze regels uit het beginprogramma geven de variabelen vaste waarden:

```java
int getal1 = 5;
int getal2 = 8;
```

We vervangen ze door twee vragen en twee Scanner-aanroepen:

```java
System.out.print("Wat is het eerste gehele getal? ");
int getal1 = scanner.nextInt();

System.out.print("Wat is het tweede gehele getal? ");
int getal2 = scanner.nextInt();
```

`scanner.nextInt()` leest een geheel getal. Dat getal wordt rechts van `=` verkregen en links ervan opgeslagen in de variabele.

We moeten de Scanner nog beschikbaar maken en aanmaken. Dat zie je in het complete programma hieronder.

**De `if-else` en de printregels daarin blijven precies hetzelfde.** Ze gebruiken nog steeds `getal1` en `getal2`, ongeacht hoe die variabelen hun waarden hebben gekregen.

## Het complete programma

Werk verder in `KleinsteGetal.java`. Gebruik deze code. Als er bovenaan al een `package`-regel staat, laat die dan staan, boven de import.

```java
import java.util.Scanner;

public class KleinsteGetal {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Wat is het eerste gehele getal? ");
        int getal1 = scanner.nextInt();

        System.out.print("Wat is het tweede gehele getal? ");
        int getal2 = scanner.nextInt();

        if (getal1 < getal2) {
            System.out.println(getal1);
        } else {
            System.out.println(getal2);
        }
    }
}
```

### Uitvoeren in Eclipse

1. Sla het bestand op en klik op **Run**.
2. Klik in de **Console**, achter de eerste vraag.
3. Typ een geheel getal en druk op **Enter**.
4. Typ bij de tweede vraag nog een geheel getal en druk op **Enter**.
5. Bekijk de geprinte eindwaarde.

Voorbeeld van de interactie, waarbij de gebruiker `5` en `8` typt:

```text
Wat is het eerste gehele getal? 5
Wat is het tweede gehele getal? 8
5
```

De vragen worden door het programma geprint. De getallen achter de vragen worden door de gebruiker getypt. De laatste regel is het resultaat van het programma.

> Als er nog geen invoer beschikbaar is, wacht het programma bij `scanner.nextInt()`. Het printen van de vraag zorgt niet voor het wachten; het lezen van de invoer doet dat.

## Wat gebeurt er in de code?

### 1. Scanner beschikbaar maken

```java
import java.util.Scanner;
```

Met deze import kun je de klasse `Scanner` in je code gebruiken.

### 2. Eén Scanner aanmaken

```java
Scanner scanner = new Scanner(System.in);
```

Deze regel maakt een Scanner die leest uit de standaardinvoer, in Eclipse meestal de Console. De Scanner krijgt de naam `scanner`.

Je maakt hem **één keer** aan en gebruikt dezelfde Scanner voor beide getallen. Je hoeft hier nog niet precies te begrijpen hoe `new` werkt.

### 3. Een vraag stellen

```java
System.out.print("Wat is het eerste gehele getal? ");
```

`print()` toont de vraag zonder meteen een nieuwe regel te beginnen. Daardoor kan de gebruiker het antwoord achter de vraag typen.

`println()` begint na het printen wél een nieuwe regel.

### 4. Het antwoord lezen en opslaan

```java
int getal1 = scanner.nextInt();
```

- `scanner.nextInt()` leest het volgende gehele getal en levert een waarde van het type `int` op.
- Die waarde wordt opgeslagen in `getal1`.
- De volgende aanroep van `scanner.nextInt()` leest het volgende getal. Dat slaan we op in `getal2`.

Je gebruikt de Scanner hier als een **black box**: je weet wat de methode doet, zonder te hoeven weten hoe Java het lezen intern regelt.

### 5. De getallen verwerken

De bestaande `if-else` gebruikt de ingelezen waarden en print de kleinste. Bij gelijke getallen wordt die gedeelde waarde één keer geprint.

De precieze uitleg van de vergelijking en de vertakking volgt in het volgende onderdeel.

## Test opnieuw

Gebruik de invoer-uitvoertabel uit `blackbox.md`, inclusief het testgeval dat je zelf hebt bedacht.

1. Bekijk per rij de twee getallen en je verwachte uitvoer.
2. Start het programma en typ de twee getallen in de gevraagde volgorde.
3. Noteer de werkelijke eindwaarde van deze versie van het programma.
4. Vergelijk die met je verwachting.
5. Start het programma opnieuw voor de volgende rij.

**Vergelijk alleen de geprinte eindwaarde met je verwachte uitvoer.** De vraagteksten zijn geen onderdeel van die vergelijking.

Je hoeft nu geen waarden in de code te veranderen. Het programma leest bij elke nieuwe uitvoering de getallen die je typt.

Controleer opnieuw beide volgordes, gelijke getallen, negatieve getallen en nul. De manier van invoeren is veranderd, maar het gewenste resultaat niet.

## Zelf aanpassen

Werk steeds in `KleinsteGetal.java`. Laat de variabelenamen en de `if-else` ongewijzigd.

1. Verander de vraagteksten. Maak duidelijk dat de gebruiker ook negatieve gehele getallen en nul mag invoeren.
2. Vervang bij beide vragen `System.out.print()` door `System.out.println()`. Voorspel eerst wat er aan de Console-interactie verandert en voer het programma daarna uit.
3. Controleer met twee verschillende invoerparen dat de geprinte eindwaarde nog steeds klopt. Leg uit waarom andere vraagteksten of een andere regelindeling de berekening niet veranderen.

## Onthouden

1. Maak één Scanner met `new Scanner(System.in)` en hergebruik die.
2. Stel een vraag met `System.out.print(...)` of `System.out.println(...)`.
3. Lees het antwoord met een Scanner-methode die past bij het soort invoer.
4. Sla het antwoord op in een variabele van het juiste type.
5. Gebruik die variabele in de rest van je programma.

In [het volgende onderdeel](booleaans_basis.md) leer je hoe de vergelijking tussen `getal1` en `getal2` de keuze in de `if-else` bepaalt.

## Let op bij invoer

- **Een geheel getal bij `nextInt()`:** typ bijvoorbeeld `16`, `-3` of `0`. Bij tekst of een kommagetal kan Scanner de invoer niet als `int` lezen en ontstaat er een fout. Start het programma dan opnieuw en voer gehele getallen in. Het automatisch opvangen van zulke fouten behandelen we hier nog niet.
- **Een regel tekst na een getal:** na `nextInt()` kan de regelovergang nog klaarstaan. Een direct daaropvolgende `nextLine()` leest dan eerst de rest van die regel, vaak een lege tekst. Wil je daarna een nieuwe regel tekst lezen, gebruik dan eerst een losse `scanner.nextLine();` om die rest op te lezen.
- **Het decimaalteken bij `nextDouble()`:** of je een punt of komma moet gebruiken, hangt af van de locale-instelling van de Scanner. Ga er dus niet van uit dat beide altijd werken.

## Andere Scanner-methodes

De methode bepaalt welk soort waarde je leest. De voorbeelden hieronder gebruiken een Scanner met de naam `scanner` en slaan het resultaat op in een variabele. Het zijn losse voorbeelden, geen uitbreiding van het kleinste-getalprogramma.

| Methodenaam | Beschrijving | Voorbeeld |
|---|---|---|
| `next()` | Leest het volgende stukje tekst tot aan witruimte, zoals een spatie. | `String woord = scanner.next();` |
| `nextLine()` | Leest de rest van de huidige regel tekst, inclusief eventuele spaties maar zonder de regelovergang. | `String naam = scanner.nextLine();` |
| `nextInt()` | Leest het volgende gehele getal als `int`. | `int getal = scanner.nextInt();` |
| `nextDouble()` | Leest het volgende getal als `double`, bijvoorbeeld een getal met decimalen. | `double temperatuur = scanner.nextDouble();` |
| `nextBoolean()` | Leest `true` of `false` als `boolean`. Dit type behandelen we in het volgende onderdeel. | `boolean doorgaan = scanner.nextBoolean();` |