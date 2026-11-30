# Invoer via de Console

In [het vorige onderdeel](blackbox.md) gaf je `getal1` en `getal2` vaste waarden in de code. Om andere getallen te testen, moest je die waarden aanpassen en het programma opnieuw uitvoeren.

Nu laat je de **gebruiker** tijdens het uitvoeren twee getallen typen. Met Java’s `Scanner` lees je die invoer en sla je de getallen op in variabelen.

Het doel blijft hetzelfde: **print de kleinste van twee gehele getallen**. Alleen de manier waarop het programma de getallen krijgt, verandert.

## Inhoud

1. [Van vaste waarden naar gebruikersinvoer](#van-vaste-waarden-naar-gebruikersinvoer)
2. [Het complete programma](#het-complete-programma)
3. [Wat gebeurt er in de code?](#wat-gebeurt-er-in-de-code)
4. [Test met gebruikersinvoer](#test-met-gebruikersinvoer)
5. [Zelf aanpassen](#zelf-aanpassen)
6. [Onthouden](#onthouden)
7. [Andere Scanner-methodes](#andere-scanner-methodes)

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


Eerst moet je de Scanner nog beschikbaar maken en aanmaken. Dat zie je in het complete programma hieronder.

## Het complete programma

Werk verder in `KleinsteGetal.java`. Gebruik deze code.

1. Zet de import boven de klasse. Laat een eventuele `package`-regel daar nog boven staan.
2. Maak de Scanner aan het begin van `main` aan.
3. Vervang de vaste toekenningen door de vragen en invoerregels.

Je krijgt dan:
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

### Invoer typen in Eclipse

Sla het bestand op en voer het programma uit.

1. Sla het bestand op en klik op **Run**.
2. Klik in de **Console**, achter de eerste vraag.
3. Typ een geheel getal en druk op **Enter**.
4. Typ bij de tweede vraag nog een geheel getal en druk op **Enter**.
5. Bekijk de geprinte eindwaarde.

**Voorbeeld van de interactie**, waarbij de gebruiker `5` en `8` typt:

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

### 2. Een Scanner aanmaken

```java
Scanner scanner = new Scanner(System.in);
```

Een **Scanner** kan getallen en tekst uit invoer lezen. Deze regel maakt een Scanner die leest uit `System.in`: de standaardinvoer, in Eclipse meestal de Console.

Via de variabele `scanner` gebruik je deze Scanner. Je maakt **één Scanner** aan en gebruikt die voor beide getallen.

### 3. Een vraag stellen

```java
System.out.print("Wat is het eerste gehele getal? ");
```

`print()` toont de vraag zonder meteen een nieuwe regel te beginnen. Daardoor kan de gebruiker het antwoord achter de vraag typen.

### 4. Het antwoord lezen en opslaan

```java
int getal1 = scanner.nextInt();
```

`nextInt` is een **methode** van Scanner. Met `scanner.nextInt()` roep je die methode aan.

- De methode leest het volgende gehele getal en **geeft dat terug** als een waarde van het type `int`.
- Die waarde wordt opgeslagen in `getal1`.
- De volgende aanroep van `scanner.nextInt()` leest het volgende getal. Dat slaan we op in `getal2`.

Anders dan `println()` laat `nextInt()` zelf niets op het scherm zien. De methode levert een waarde op die je in je programma kunt gebruiken.

> **Let op:** voer **gehele getallen** in, bijvoorbeeld `16`, `-3` of `0`. Bij tekst of een getal met decimalen ontstaat een fout en stopt dit programma. Start het dan opnieuw en voer gehele getallen in.

## Test met gebruikersinvoer
Gebruik de **vijf testgevallen uit [je tabel bij black box](blackbox.md#voorspel-de-uitvoer)**. De verwachte uitvoer blijft hetzelfde: je programma moet nog steeds de kleinste waarde printen.

Hergebruik die tabel en laat alles staan. Is de **Werkelijke uitvoer** van deze versie bij elk testgeval hetzelfde als die van de vorige versie?


## Zelf aanpassen

Laat de variabelenamen en de `if-else` ongewijzigd.

1. Verander de vraagteksten. Maak duidelijk dat de gebruiker ook negatieve gehele getallen en nul mag invoeren.
2. Vervang bij beide vragen `System.out.print()` door `System.out.println()`. Voorspel eerst wat er aan de Console-interactie verandert en voer het programma daarna uit.

Controleer na je wijzigingen opnieuw de een van je testgevallen. De plaats waar je typt kan veranderen, maar de geprinte eindwaarde moet hetzelfde blijven.

## Onthouden

1. Maak één Scanner met `new Scanner(System.in)` en hergebruik die.
2. Stel een vraag met `System.out.print(...)` of `System.out.println(...)`.
3. Lees het antwoord met een **Scanner-methode** die past bij het **soort invoer**.
4. Sla het antwoord op in een variabele van het juiste type.
5. Gebruik die variabele in de rest van je programma.


## Andere Scanner-methodes

De methode bepaalt welk soort waarde je leest. De voorbeelden gebruiken een Scanner met de naam `scanner` en slaan het resultaat op in een variabele van de juiste **type**.

| Methodenaam | Beschrijving | Voorbeeld |
|---|---|---|
| `next()` | Leest het volgende stukje tekst tot aan witruimte, zoals een spatie. | `String woord = scanner.next();` |
| `nextLine()` | Leest de rest van de huidige regel, zonder de regelovergang. | `String naam = scanner.nextLine();` |
| `nextInt()` | Leest het volgende gehele getal als `int`. | `int getal = scanner.nextInt();` |
| `nextDouble()` | Leest het volgende getal als `double`. | `double temperatuur = scanner.nextDouble();` |
| `nextBoolean()` | Leest `true` of `false` als `boolean`. | `boolean doorgaan = scanner.nextBoolean();` |

In [het volgende onderdeel](booleaans_basis.md) leer je hoe de vergelijking tussen `getal1` en `getal2` de keuze in de `if-else` bepaalt.
