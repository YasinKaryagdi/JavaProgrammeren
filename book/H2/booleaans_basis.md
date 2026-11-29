# Vergelijkingen en booleans

**Hoofdvraag:** hoe kan een programma bepalen of een ingevoerde score het doel haalt?

## Begin met een ja/nee-vraag

Het doel is **10 punten of meer**. Is het doel gehaald bij:

| Ingevoerde punten | Is het doel gehaald? (ja/nee) |
|---:|---|
| 8 | |
| 10 | |
| 12 | |

Vul eerst zelf ja of nee in. Het gaat om de **ingevoerde score, zonder bonuspunt**.

## Van ja/nee naar een vergelijking

In Java schrijf je de vraag “zijn de punten minstens 10?” als:

```java
punten >= 10
```

De operator `>=` betekent **groter dan of gelijk aan**. Java rekent de vergelijking uit. Het antwoord is `true` (waar) of `false` (onwaar).

| Ingevoerde punten | Vergelijking | Uitkomst |
|---:|---|---|
| 8 | `8 >= 10` | `false` |
| 10 | `10 >= 10` | `true` |
| 12 | `12 >= 10` | `true` |

Een waarde die waar of onwaar is, heeft in Java het type `boolean`. Je kunt de uitkomst van de vergelijking in een boolean-variabele opslaan:

```java
int punten = 10;
boolean doelGehaald = punten >= 10;

System.out.println("Doel gehaald: " + doelGehaald);
```

De uitvoer is:

```text
Doel gehaald: true
```

## De PuntenApp doet een doelcheck

In de eerdere versie telde de PuntenApp één bonuspunt op. Nu vervangen we die berekening door een doelcheck. Deze controle gebruikt de **ingevoerde score**, zonder bonus.

Maak of vervang `PuntenApp.java` met deze volledige klasse:

```java
import java.util.Scanner;

public class PuntenApp {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Wat is je naam? ");
        String naam = invoer.nextLine();

        System.out.print("Hoeveel punten heb je? ");
        int punten = invoer.nextInt();

        boolean doelGehaald = punten >= 10;

        System.out.println(naam + ": doel gehaald = " + doelGehaald);
    }
}
```

De bestandsnaam en de naam achter `public class` zijn allebei `PuntenApp`. Voer het programma uit met bijvoorbeeld `Noor` als naam. Test de score met **9, 10 en 11 punten**.

| Ingevoerde punten | Gewenste uitvoer: doel gehaald |
|---:|---|
| 9 | `false` |
| 10 | `true` |
| 11 | `true` |

Je test net onder de grens, precies op de grens en net boven de grens. Vooral de test met 10 punten controleert of “10 of meer” goed is verwerkt.

## Vergelijkingsoperatoren

Nu je een concreet voorbeeld hebt gezien, kun je deze operatoren herkennen. De voorbeelden gaan in deze les over getallen.

| Operator | Betekenis | Voorbeeld | Uitkomst |
|---|---|---|---|
| `==` | is gelijk aan | `8 == 8` | `true` |
| `!=` | is niet gelijk aan | `8 != 5` | `true` |
| `<` | is kleiner dan | `5 < 8` | `true` |
| `>` | is groter dan | `5 > 8` | `false` |
| `<=` | is kleiner dan of gelijk aan | `8 <= 8` | `true` |
| `>=` | is groter dan of gelijk aan | `10 >= 10` | `true` |

### Let op: `=` en `==` betekenen iets anders

- Met `=` ken je een waarde toe aan een variabele.
- Met `==` vergelijk je twee waarden.

```java
int punten = 8; // Sla 8 op in punten.
boolean heeftAchtPunten = punten == 8; // Vergelijk punten met 8.
```

`heeftAchtPunten` krijgt de waarde `true`.

## Zelf proberen

Neem `int punten = 7;`. Vul eerst je voorspellingen in. Voer daarna de regels uit en vergelijk.

| Vergelijking | Mijn voorspelling |
|---|---|
| `punten >= 6` | |
| `punten == 7` | |
| `punten != 7` | |
| `punten < 6` | |

Los codefragment: zet deze regels in de `main`-methode van een klasse om ze uit te voeren.

```java
int punten = 7;

System.out.println(punten >= 6);
System.out.println(punten == 7);
System.out.println(punten != 7);
System.out.println(punten < 6);
```

<details>
  <summary>Voorspellingen ter controle</summary>
  <p>De uitkomsten zijn achtereenvolgens <code>true</code>, <code>true</code>, <code>false</code> en <code>false</code>.</p>
</details>

## Onthouden

- Een `boolean` heeft als waarde `true` of `false`.
- Een vergelijking levert `true` of `false` op.
- `=` kent een waarde toe; `==` vergelijkt waarden.
- In deze les vergelijk je één voorwaarde met getallen. Meerdere voorwaarden combineren en keuzes maken met `if` komen later.

## Verder

Je kunt nu invoer vergelijken met een doel. In [Toepassen: haal je het doel?](oefeningen_week2.md) leg je eerst verwachtingen vast, onderzoek je een foutieve vergelijking en breid je het programma daarna zelf uit.
