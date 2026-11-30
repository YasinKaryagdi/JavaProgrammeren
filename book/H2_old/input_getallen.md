# Getallen invoeren en gebruiken

**Hoofdvraag:** hoe lees je een getal in en gebruik je het in een berekening?

De PuntenApp kan nu een naam lezen. We breiden hem uit met een score. De gebruiker voert de naam in, daarna het aantal punten. Het programma telt één bonuspunt bij de ingevoerde score op.

## Scanner-methodes en typen

De Scanner-methode bepaalt welk soort waarde je leest. De variabele waarin je de waarde opslaat, moet bij dat type passen.

| Scanner-methode | Leest | Type resultaat |
|---|---|---|
| `nextLine()` | Een hele regel tekst | `String` |
| `nextInt()` | Een geheel getal | `int` |
| `nextDouble()` | Een kommagetal | `double` |

`nextLine()` geeft dus een `String` terug; `nextInt()` geeft een `int` terug. Een `double` kan cijfers achter de komma bevatten.

## De PuntenApp uitbreiden

Vervang de inhoud van `PuntenApp.java` door deze complete versie. De bestandsnaam blijft `PuntenApp.java` en de klasse heet `PuntenApp`.

```java
import java.util.Scanner;

public class PuntenApp {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Wat is je naam? ");
        String naam = invoer.nextLine();

        System.out.print("Hoeveel punten heb je? ");
        int punten = invoer.nextInt();

        int puntenMetBonus = punten + 1;

        System.out.println("Hallo " + naam + "!");
        System.out.println("Punten met één bonuspunt: " + puntenMetBonus);
    }
}
```

De volgorde is **tekst lezen → getal lezen**. Eerst leest `nextLine()` de naam, daarna leest `nextInt()` de score. In dit voorbeeld gebruiken we niet direct na `nextInt()` nog een `nextLine()`.

### Voorspel en test

Vul eerst de uitkomst in die je verwacht. Voer daarna de drie tests uit.

| Invoer: punten | Verwachte uitvoer: punten met bonus | Werkelijke uitvoer |
|---:|---:|---:|
| 0 | 1 | |
| 2 | 3 | |
| 11 | 12 | |

Als de naam wordt gevraagd, kun je bij alle drie de tests dezelfde naam invoeren.

## Een kommagetal lezen met `nextDouble()`

Een **los codefragment** is code die je in de aangegeven plek van een bestaand programma zet. Hieronder staat juist een volledig programma, zodat je het meteen kunt uitvoeren. Maak `DoubleVoorbeeld.java` met de klasse `DoubleVoorbeeld`.

```java
import java.util.Scanner;

public class DoubleVoorbeeld {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Typ een kommagetal: ");
        double getal = invoer.nextDouble();

        System.out.println("Je typte: " + getal);
    }
}
```

`nextDouble()` leest een getal met decimalen. Welk decimaalteken je invoert, kan afhangen van de locale en instellingen van Java. Probeer bijvoorbeeld `2.5`; als dat niet wordt geaccepteerd, probeer `2,5`.

## Herkenningsvraag

Wat kan er gebeuren als het programma bij `nextInt()` een tekstantwoord krijgt, bijvoorbeeld `zes`?

<details>
  <summary>Bekijk een mogelijk antwoord</summary>
  <p><code>nextInt()</code> verwacht een geheel getal. De tekst kan niet als <code>int</code> worden gelezen, waardoor het programma kan stoppen met een foutmelding. Foutafhandeling behandelen we later.</p>
</details>

## Verder

Het programma leest invoer en laat een resultaat zien. Maar klopt dat resultaat ook? Daarvoor gebruiken we de voorbeelden die we vooraf hebben bedacht. Ga verder naar [Testen met voorbeelden](testen.md).
