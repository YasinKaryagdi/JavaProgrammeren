# Fouten opsporen met debug-prints

**Hoofdvraag:** hoe onderzoek je waar een programma een verkeerde uitkomst maakt?

Een **bug** is een fout in een programma. Bij **debuggen** onderzoek je waar de fout ontstaat, herstel je de code en test je opnieuw.

## Een mislukte test in de PuntenApp

De opdracht is: tel **één** bonuspunt bij de ingevoerde score op.

| Invoer: punten | Gewenste uitvoer | Werkelijke uitvoer |
|---:|---:|---:|
| 2 | 3 | 4 |

De werkelijke uitvoer wijkt af van de gewenste uitvoer. Dat is een aanwijzing: de code doet iets anders dan de opdracht.

### De bewust foutieve code

Dit is een oefenprogramma met opzettelijk een logische fout. De code is nog niet hersteld. Gebruik `PuntenApp.java` en voer hem uit met score `2`.

```java
import java.util.Scanner;

public class PuntenApp {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Wat is je naam? ");
        String naam = invoer.nextLine();

        System.out.print("Hoeveel punten heb je? ");
        int punten = invoer.nextInt();

        int puntenMetBonus = punten + 2; // Bewuste logische fout: er komt 2 bij.

        System.out.println("Hallo " + naam + "!");
        System.out.println("Punten met één bonuspunt: " + puntenMetBonus);
    }
}
```

Voorspel eerst wat de huidige code met invoer `2` zal printen. Voer het programma daarna uit en vergelijk je voorspelling met de gewenste uitvoer en de werkelijke uitvoer.

## Onderzoek met debug-prints

We willen apart controleren of de score goed is ingelezen en wat de berekening oplevert. Zet deze tijdelijke regels **na de berekening en vóór de gewone uitvoer**:

```java
System.out.println("[DEBUG] punten = " + punten);
System.out.println("[DEBUG] puntenMetBonus = " + puntenMetBonus);
```

Bij naam `Noor` en punten `2` zie je onder andere:

```text
[DEBUG] punten = 2
[DEBUG] puntenMetBonus = 4
Punten met één bonuspunt: 4
```

De ingevoerde score is goed. De berekende score is niet goed: er zijn twee punten bij opgeteld in plaats van één. Herstel de regel met de berekening. Voer daarna dezelfde test opnieuw uit en controleer dat de uitvoer `3` is. Verwijder de tijdelijke `[DEBUG]`-regels zodra je klaar bent.

### Stappenplan

1. Voer het programma uit met invoer die het probleem laat zien.
2. Noteer de gewenste en de werkelijke uitvoer.
3. Bedenk welke waarden je wilt controleren.
4. Voeg op die plek tijdelijke `[DEBUG]`-prints toe.
5. Voer het programma opnieuw uit en bekijk de waarden.
6. Herstel de oorzaak en voer dezelfde test opnieuw uit.
7. Verwijder de tijdelijke debug-prints.

## Drie soorten fouten

- **Compileerfout:** Java kan de code niet vertalen, bijvoorbeeld door een ontbrekende puntkomma. Het programma start niet.
- **Runtimefout:** er ontstaat een fout terwijl het programma draait. Het programma kan dan stoppen.
- **Logische fout:** het programma draait, maar geeft een verkeerde uitkomst. De bonusberekening hierboven is een logische fout.

In deze les onderzoek je fouten met uitvoer en debug-prints. Foutafhandeling behandelen we later.

## Zelf proberen: gemiddelde in Magister

Je wilt het gemiddelde van drie cijfers berekenen. In de code hieronder zitten **twee logische fouten**. Laat beide fouten staan terwijl je de tests uitvoert.

Maak `Gemiddelde.java` met de klasse `Gemiddelde`:

```java
import java.util.Scanner;

public class Gemiddelde {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Cijfer 1: ");
        double cijfer1 = invoer.nextDouble();

        System.out.print("Cijfer 2: ");
        double cijfer2 = invoer.nextDouble();

        System.out.print("Cijfer 3: ");
        double cijfer3 = invoer.nextDouble();

        double totaal = cijfer1 + cijfer2 + cijfer2;
        double gemiddelde = totaal / 2;

        System.out.println("Gemiddelde: " + gemiddelde);
    }
}
```

Gebruik beide tests. Het verwachte gemiddelde is het echte gemiddelde van de drie ingevoerde cijfers.

| Test | Cijfer 1 | Cijfer 2 | Cijfer 3 | Gewenste uitvoer: gemiddelde | Voorspelling bij huidige code | Werkelijke uitvoer |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 6 | 2 | 7 | 5.0 | 5.0 | |
| 2 | 6 | 8 | 10 | 8.0 | 11.0 | |

1. Voorspel de uitvoer van de huidige code bij beide tests.
2. Voer test 1 uit. De uitkomst is toevallig gelijk aan het gewenste gemiddelde. Dat bewijst niet dat de berekening klopt.
3. Voer test 2 uit. Vergelijk de werkelijke uitvoer met de gewenste uitvoer.
4. Zet tijdelijk `[DEBUG]`-prints vóór de uitvoerregel voor `cijfer1`, `cijfer2`, `cijfer3`, `totaal` en `gemiddelde`.
5. Gebruik de waarden om **beide** fouten te vinden. Controleer welke cijfers worden opgeteld en door welk getal de som wordt gedeeld.
6. Herstel de code en voer beide tests opnieuw uit.
7. Verwijder de tijdelijke debug-prints.

<details>
  <summary>Oplossing ter controle na je eigen poging</summary>
  <p>De derde score moet in de som worden gebruikt en de som van drie cijfers moet door 3 worden gedeeld. De twee juiste regels zijn:</p>
  <pre><code>double totaal = cijfer1 + cijfer2 + cijfer3;
double gemiddelde = totaal / 3;</code></pre>
  <p>Bij test 1 is het gemiddelde 5.0. Bij test 2 is het gemiddelde 8.0. Beide tests moeten na de reparatie kloppen.</p>
</details>

## Verder

Tot nu toe gaf het programma tekst of een getal als uitvoer. Het kan ook een vraag beantwoorden met waar of onwaar, bijvoorbeeld: zijn er genoeg punten gehaald? Ga verder naar [Vergelijkingen en booleans](booleaans_basis.md).
