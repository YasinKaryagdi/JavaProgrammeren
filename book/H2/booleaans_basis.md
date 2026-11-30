# Booleans en keuzes met if-else

In [het vorige onderdeel](input.md) liet je de gebruiker twee getallen invoeren. De `if-else` bepaalde welke waarde werd geprint.

Nu onderzoeken we hoe die keuze werkt. De vergelijking `getal1 < getal2` levert geen getal op, maar **`true` of `false`**: waar of onwaar.

## Inhoud

1. [Een boolean: waar of onwaar](#een-boolean-waar-of-onwaar)
2. [Getallen vergelijken](#getallen-vergelijken)
3. [Een vergelijking opslaan en printen](#een-vergelijking-opslaan-en-printen)
4. [Een keuze maken met if-else](#een-keuze-maken-met-if-else)
5. [De vergelijking rechtstreeks gebruiken](#de-vergelijking-rechtstreeks-gebruiken)
6. [Een vertakking binnen een vertakking](#een-vertakking-binnen-een-vertakking)
7. [Zelf proberen](#zelf-proberen)
8. [Antwoorden en uitleg](#antwoorden-en-uitleg)
9. [Onthouden](#onthouden)

## Een boolean: waar of onwaar

Een variabele van het type **`boolean`** heeft één van twee waarden:

- `true`: waar;
- `false`: onwaar.

Een vergelijking kan zo’n waarde opleveren:

```java
int getal1 = 5;
int getal2 = 8;
boolean eersteIsKleiner = getal1 < getal2;
```

Omdat `5` kleiner is dan `8`, krijgt `eersteIsKleiner` de waarde `true`.

> Let op `true` en `false` zijn speciale Java-waarden. Schrijf ze met kleine letters en **zonder aanhalingstekens**. `"true"` is tekst, geen boolean.

## Getallen vergelijken

Een vergelijking stelt een vraag over twee waarden. Java bepaalt of het antwoord `true` of `false` is.

Voor deze tabel gebruiken we `getal1 = 5` en `getal2 = 8`.

| Operator | Betekenis | Voorbeeld | Uitkomst |
|---|---|---|---|
| `==` | is gelijk aan | `getal1 == getal2` | `false` |
| `!=` | is niet gelijk aan | `getal1 != getal2` | `true` |
| `<` | is kleiner dan | `getal1 < getal2` | `true` |
| `>` | is groter dan | `getal1 > getal2` | `false` |
| `<=` | is kleiner dan of gelijk aan | `getal1 <= getal2` | `true` |
| `>=` | is groter dan of gelijk aan | `getal1 >= getal2` | `false` |

### Let op: `=` is niet hetzelfde als `==`

- Met `=` ken je een waarde toe aan een variabele.
- Met `==` vergelijk je twee waarden.

```java
int getal1 = 5;
int getal2 = 8;
boolean getallenZijnGelijk = getal1 == getal2;
```

In de laatste regel gebeurt eerst de vergelijking rechts van `=`. De uitkomst daarvan, `false`, wordt opgeslagen in `getallenZijnGelijk`.

## Een vergelijking opslaan en printen

Je kunt de uitkomst van een vergelijking printen om die te onderzoeken:

```java
int getal1 = 5;
int getal2 = 8;
boolean eersteIsKleiner = getal1 < getal2;

System.out.println(eersteIsKleiner);
```

De uitvoer is:

```text
true
```

De variabele `eersteIsKleiner` **bevat niet de kleinste waarde**. Het bevat het antwoord op de vraag: ‘Is het eerste getal kleiner dan het tweede?’

## Een keuze maken met if-else

Een `if-else` gebruikt een boolean om te kiezen welke code wordt uitgevoerd:

- Is de voorwaarde `true`? Dan wordt de **if-tak** uitgevoerd.
- Is de voorwaarde `false`? Dan wordt de **else-tak** uitgevoerd.

In ons programma zijn dat twee mogelijke printregels:

```java
if (eersteIsKleiner) {
    // Dit is de code in de if-tak
    System.out.println(getal1);
} else {
    // Dit is de code in de else tak
    System.out.println(getal2);
}
```

Er wordt precies één tak uitgevoerd. Daarna gaat het programma verder met eventuele code ná de hele vertakking.

### Het complete programma

Werk verder in `KleinsteGetal.java`. Als er een `package`-regel staat, laat die dan boven de import staan.

Deze versie slaat de vergelijking eerst op in een boolean. Een tijdelijke printregel maakt de uitkomst van de vergelijking zichtbaar.

```java
import java.util.Scanner;

public class KleinsteGetal {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Wat is het eerste gehele getal? ");
        int getal1 = scanner.nextInt();

        System.out.print("Wat is het tweede gehele getal? ");
        int getal2 = scanner.nextInt();

        boolean eersteIsKleiner = getal1 < getal2;
        System.out.println("Eerste getal kleiner: " + eersteIsKleiner); // <- tijdelijk printregel

        if (eersteIsKleiner) {
            System.out.println(getal1);
        } else {
            System.out.println(getal2);
        }
    }
}
```

Bij invoer `5` en `8` verschijnen na de vragen:

```text
Eerste getal kleiner: true
5
```

Bij invoer `8` en `5` verschijnen:

```text
Eerste getal kleiner: false
5
```

De boolean-print is een hulpmiddel om de keuze te onderzoeken. De **laatste regel** blijft de kleinste waarde. Verwijder de tijdelijke printregel zodra je de vergelijking begrijpt.

### Haakjes, accolades en inspringing

- Tussen de ronde haakjes `(` en `)` na `if` staat de voorwaarde.
- De accolades `{` en `}` geven aan welke regels de code bij een tak horen.
- Spring de code binnen een tak in met witregels. Zo zie je makkelijker welke regels bij elkaar horen.

<!-- ### Wat gebeurt er bij gelijke getallen?

Bij `getal1 = 6` en `getal2 = 6` is `getal1 < getal2` gelijk aan `false`: het eerste getal is niet kleiner.

Het programma voert daarom de `else` uit en print `getal2`, dus `6`.

**‘Niet kleiner’ betekent niet automatisch ‘groter’. De getallen kunnen ook gelijk zijn.** Bij deze vergelijking omvat de `else` beide situaties. -->

## De vergelijking rechtstreeks gebruiken

Een vergelijking levert zelf al een boolean op. Daarom mag die rechtstreeks tussen de haakjes van `if` staan:

```java
if (getal1 < getal2) {
    System.out.println(getal1);
} else {
    System.out.println(getal2);
}
```

Dit is de schrijfwijze uit ons oorspronkelijke programma. Voor de keuze heeft deze code hetzelfde effect als `if (eersteIsKleiner)`, zolang die variabele de uitkomst van deze vergelijking bevat.

Een aparte booleanvariabele is dus **niet verplicht**. Het kan wel helpen om de voorwaarde een duidelijke naam te geven of de uitkomst te onderzoeken.


## Een vertakking binnen een vertakking

Soms wil je binnen een gekozen tak nog een keuze maken. Dat heet een **geneste vertakking**.

In dit voorbeeld onderscheiden we drie situaties:

1. De getallen zijn gelijk.
2. Het eerste getal is kleiner.
3. Het tweede getal is kleiner.

De buitenste vergelijking is `getal1 <= getal2`. Als die `true` is, weten we nog niet of het eerste getal kleiner is óf dat de getallen gelijk zijn. Daarom vergelijken we binnen die tak nog een keer.

Gebruik deze versie in hetzelfde bestand. De extra tekstmeldingen laten zien welke tak wordt uitgevoerd. De kleinste waarde wordt nog steeds één keer geprint, op de laatste regel.

```java
import java.util.Scanner;

public class KleinsteGetal {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Wat is het eerste gehele getal? ");
        int getal1 = scanner.nextInt();

        System.out.print("Wat is het tweede gehele getal? ");
        int getal2 = scanner.nextInt();

        if (getal1 <= getal2) {
            if (getal1 == getal2) {
                System.out.println("De getallen zijn gelijk.");
            } else {
                System.out.println("Het eerste getal is kleiner.");
            }

            System.out.println(getal1);
        } else {
            System.out.println("Het tweede getal is kleiner.");
            System.out.println(getal2);
        }
    }
}
```

### Welke else hoort bij welke if?

- De **binnenste `else`** hoort bij `if (getal1 == getal2)`.
- De **buitenste `else`** hoort bij `if (getal1 <= getal2)`.

De accolades laten zien waar elk blok eindigt. De inspringing helpt je die structuur te lezen.

### Volg de keuzes

Bij invoer `5` en `8`:

1. `getal1 <= getal2` is `true`: het programma gaat de buitenste if-tak in.
2. `getal1 == getal2` is `false`: het voert de binnenste else-tak uit.
3. Het print `Het eerste getal is kleiner.`.
4. Na de binnenste vertakking print het `getal1`, dus `5`.

Bij invoer `8` en `5` is de buitenste voorwaarde `false`. Het programma gaat direct naar de buitenste else-tak. **De binnenste vergelijking wordt dan niet uitgevoerd.**

<!-- ## Zelf proberen

### 1. Voorspel de booleans

Gebruik `getal1 = 5` en `getal2 = 8`. Vul eerst de tabel in.

| Vergelijking | Mijn voorspelling |
|---|---|
| `getal1 < getal2` | |
| `getal1 == getal2` | |
| `getal1 != getal2` | |
| `getal2 >= getal1` | |

Controleer daarna door de vergelijkingen te printen. Gebruik dit fragment binnen `main`, nadat de twee variabelen hun waarden hebben gekregen:

```java
System.out.println(getal1 < getal2);
System.out.println(getal1 == getal2);
System.out.println(getal1 != getal2);
System.out.println(getal2 >= getal1);
```

### 2. Onderzoek gelijke waarden

Gebruik `getal1 = 6` en `getal2 = 6`.

1. Voorspel de uitkomst van `<`, `<=` en `==` tussen deze getallen.
2. Controleer je voorspellingen door de drie vergelijkingen te printen.
3. Welke tak kiest het oorspronkelijke programma met `if (getal1 < getal2)`?
4. Stel dat je daarin alleen `<` vervangt door `<=`. Verandert bij gelijke waarden de gekozen tak? Verandert ook de geprinte waarde?

### 3. Test de geneste vertakking

Vul de verwachte melding en eindwaarde in voordat je de geneste versie uitvoert.

| `getal1` | `getal2` | Verwachte melding | Verwachte eindwaarde |
|---:|---:|---|---:|
| 5 | 8 | | |
| 8 | 5 | | |
| 6 | 6 | | |
| -3 | 2 | | |
| 0 | 0 | | |

Voer daarna elke test uit en vergelijk de resultaten met je verwachtingen.

Leg bij elke rij uit:

- Is de buitenste voorwaarde `true` of `false`?
- Wordt de binnenste vergelijking uitgevoerd?
- Welke tak of takken worden gekozen?

Wijs tot slot aan bij welke `if` iedere `else` hoort. Gebruik de accolades om je antwoord te controleren.

## Antwoorden en uitleg

Probeer de opdrachten eerst zelf. Klap daarna de antwoorden open.

```{raw} html
<details>
  <summary>1. Voorspel de booleans</summary>

  <p>Bij <code>getal1 = 5</code> en <code>getal2 = 8</code>:</p>
  <ul>
    <li><code>getal1 &lt; getal2</code>: <code>true</code>.</li>
    <li><code>getal1 == getal2</code>: <code>false</code>.</li>
    <li><code>getal1 != getal2</code>: <code>true</code>.</li>
    <li><code>getal2 &gt;= getal1</code>: <code>true</code>.</li>
  </ul>
</details>

<details>
  <summary>2. Onderzoek gelijke waarden</summary>

  <p>Bij twee keer <code>6</code> is <code>getal1 &lt; getal2</code> onwaar, maar zijn <code>getal1 &lt;= getal2</code> en <code>getal1 == getal2</code> waar.</p>
  <p>Het oorspronkelijke programma met <code>&lt;</code> kiest de else-tak en print <code>getal2</code>. Met <code>&lt;=</code> kiest het de if-tak en print het <code>getal1</code>. De gekozen tak verandert, maar de uitvoer blijft <code>6</code>, omdat beide variabelen dezelfde waarde hebben.</p>
</details>

<details>
  <summary>3. Test de geneste vertakking</summary>

  <ul>
    <li><strong>5 en 8:</strong> buitenste if-tak, binnenste else-tak. Melding: ‘Het eerste getal is kleiner.’ Eindwaarde: <code>5</code>.</li>
    <li><strong>8 en 5:</strong> buitenste else-tak. De binnenste vergelijking wordt niet uitgevoerd. Melding: ‘Het tweede getal is kleiner.’ Eindwaarde: <code>5</code>.</li>
    <li><strong>6 en 6:</strong> buitenste if-tak, binnenste if-tak. Melding: ‘De getallen zijn gelijk.’ Eindwaarde: <code>6</code>.</li>
    <li><strong>-3 en 2:</strong> buitenste if-tak, binnenste else-tak. Melding: ‘Het eerste getal is kleiner.’ Eindwaarde: <code>-3</code>.</li>
    <li><strong>0 en 0:</strong> buitenste if-tak, binnenste if-tak. Melding: ‘De getallen zijn gelijk.’ Eindwaarde: <code>0</code>.</li>
  </ul>
  <p>De binnenste <code>else</code> hoort bij <code>if (getal1 == getal2)</code>. De buitenste <code>else</code> hoort bij <code>if (getal1 &lt;= getal2)</code>.</p>
</details>
``` -->

## Onthouden

- Een `boolean` heeft de waarde `true` of `false`.
- Een vergelijking levert een boolean op.
- `=` kent een waarde toe; `==` vergelijkt waarden.
- Een `if-else` voert één van twee takken uit.
- De voorwaarde mag een booleanvariabele of een vergelijking zijn.
- Bij `<` kan de `else` ook betekenen dat de waarden gelijk zijn.
- Een geneste vertakking staat binnen een andere tak. Ze wordt alleen bereikt als die buitenste tak wordt gekozen.
- Accolades begrenzen de blokken; inspringing maakt de structuur zichtbaar.
