# Toepassen: haal je het doel?

**Hoofdvraag:** haalt de speler het doel, en hoe controleer je of je programma dat goed bepaalt?

De opdracht is steeds hetzelfde: het doel is gehaald bij **10 of meer ingevoerde punten**. Je telt **geen bonuspunt** mee.

## Inhoud

1. [Leg eerst je verwachtingen vast](#verwachtingen)
2. [Bekijk en voorspel de huidige code](#voorspel)
3. [Voer uit, vergelijk en verbeter](#uitvoeren)
4. [Uitbreiden: laat de speler het doel kiezen](#uitbreiden)
5. [Afronden](#afronden)

## 1. Leg eerst je verwachtingen vast {#verwachtingen}

Een speler voert punten in. Het doel is 10 of meer punten. Vul in elke rij eerst de **gewenste uitkomst** in. Bekijk de code nog niet en voer nog niets uit.

| Invoer: punten | Gewenste uitkomst: doel gehaald? |
|---:|---|
| 9 | |
| 10 | |
| 11 | |

Bewaar je antwoorden. Je vergelijkt ze straks met de voorspelling van de code en de werkelijke uitvoer.

## 2. Bekijk en voorspel de huidige code {#voorspel}

Dit eerste deel is vooral een **test- en debugopdracht**: het programma is grotendeels gegeven. Bekijk nu de startcode. Let op de vergelijking.

Maak `DoelCheck.java` met de klasse `DoelCheck` en gebruik deze volledige code. De vergelijking is **bewust foutief**; herstel die nog niet.

```java
import java.util.Scanner;

public class DoelCheck {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Wat is je naam? ");
        String naam = invoer.nextLine();

        System.out.print("Hoeveel punten heb je? ");
        int punten = invoer.nextInt();

        // Bewuste fout: het doel vraagt om 10 of meer, maar de code test iets anders.
        boolean doelGehaald = punten > 10;

        System.out.println(naam + ": doel gehaald = " + doelGehaald);
    }
}
```

Voorspel wat de **huidige code** zal printen. Vul die voorspelling in zonder het programma uit te voeren.

| Invoer: punten | Gewenste uitkomst | Voorspelling bij huidige code | Werkelijke uitkomst |
|---:|---|---|---|
| 9 | `false` | | |
| 10 | `true` | | |
| 11 | `true` | | |

## 3. Voer uit, vergelijk en verbeter {#uitvoeren}

Voer nu de drie tests uit in Eclipse:

1. Klik op **Run**.
2. Klik in de **Console**.
3. Typ een naam en druk op Enter.
4. Typ achtereenvolgens `9`, `10` en `11` als punten. Start het programma voor elke test opnieuw.
5. Noteer de werkelijke uitkomst in de tabel.
6. Vergelijk de gewenste uitkomst met je voorspelling en met de werkelijke uitkomst.

De uitvoer bevat ook de naam, bijvoorbeeld `Noor: doel gehaald = false`. Noteer in de tabel alleen `true` of `false`.

### Onderzoek en herstel

Voeg tijdelijk deze debug-prints toe **na de berekening van `doelGehaald` en vóór de gewone uitvoer**:

```java
System.out.println("[DEBUG] punten = " + punten);
System.out.println("[DEBUG] doelGehaald = " + doelGehaald);
```

Voer de tests opnieuw uit en gebruik de debug-uitvoer om te controleren welke score is ingelezen en welk antwoord de vergelijking oplevert. Herstel de vergelijking zodat het doel wordt gehaald bij **10 of meer ingevoerde punten**. Voer daarna alle drie de tests opnieuw uit.

| Test | Gewenste uitkomst na herstel |
|---:|---|
| 9 punten | `false` |
| 10 punten | `true` |
| 11 punten | `true` |

De test met 10 punten is belangrijk: die controleert precies de grens van de opdracht. Haal na het testen de tijdelijke `[DEBUG]`-regels weer weg.

### Denk na

- Welke Scanner-methode leest de naam? Welke leest het aantal punten?
- Wat betekent `>=`?
- Waarom moet de test op precies 10 punten erin staan?
- Wat is het verschil tussen `=` en `==`?

## 4. Uitbreiden: laat de speler het doel kiezen {#uitbreiden}

Nu bouw je zelf verder. Breid `DoelCheck.java` uit; maak geen nieuw bestand of nieuwe klasse.

Laat het programma naast de naam en punten ook vragen hoeveel punten nodig zijn om het doel te halen. Sla dit getal op in een `int`-variabele, bijvoorbeeld `doel`. Pas daarna de vergelijking aan zodat die het **ingevoerde doel** gebruikt in plaats van het vaste getal 10.

De volgorde van de invoer is: naam als tekst, punten als geheel getal, doel als geheel getal. Gebruik de vier tests hieronder. Bij de eerste twee is het doel 10; zo controleer je ook de oorspronkelijke basistests opnieuw.

| Naam | Punten | Doel | Gewenste uitkomst: doel gehaald? |
|---|---:|---:|---|
| Tugba | 8 | 10 | `false` |
| Sam | 10 | 10 | `true` |
| Noor | 13 | 12 | `true` |
| Oli | 10 | 12 | `false` |

Voeg daarnaast zelf één test toe **op de grens**: kies punten die precies gelijk zijn aan het doel. Noteer de gewenste uitkomst en test die ook.

Leg kort uit waarom een test op de grens belangrijk is. Voer alle vier de gegeven uitbreidingstests én je eigen grensgeval uit. Gebruik `[DEBUG]` tijdelijk als je een verschil onderzoekt en verwijder de debug-prints daarna.

## 5. Afronden {#afronden}

- Sla `DoelCheck.java` op.
- Controleer opnieuw de drie basistests: 9, 10 en 11 punten, met doel 10.
- Controleer alle **vier gegeven uitbreidingstests** en je eigen grensgeval.
- Verwijder tijdelijke debug-prints.
- Lever `DoelCheck.java` in op de afgesproken plek.
