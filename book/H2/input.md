# Tekst invoeren via de console

**Hoofdvraag:** hoe leest je programma een tekstantwoord uit de console?

Met **invoer** kan iemand tijdens het uitvoeren van een programma informatie typen. In deze les leest `Scanner` één regel tekst. We beginnen met een eerste versie van de PuntenApp: de app vraagt om een naam en begroet de speler.

## Gebruiken: voer de PuntenApp uit

Maak in Eclipse een klasse met de naam `PuntenApp`. De bestandsnaam is `PuntenApp.java`. Gebruik de volledige code:

```java
import java.util.Scanner;

public class PuntenApp {
    public static void main(String[] args) {
        Scanner invoer = new Scanner(System.in);

        System.out.print("Wat is je naam? ");
        String naam = invoer.nextLine();

        System.out.println("Hallo " + naam + "!");
    }
}
```

Voer het programma uit:

1. Klik op **Run**.
2. Klik in de Eclipse-**Console**.
3. Typ je naam.
4. Druk op **Enter**.

`invoer.nextLine()` wacht totdat een regel invoer beschikbaar is. Bij deze interactie is dat nadat je je antwoord hebt getypt en op Enter hebt gedrukt. De hele regel wordt in de variabele `naam` opgeslagen.

Voorbeeld:

```text
Wat is je naam? Grote Geelstaart
Hallo Grote Geelstaart!
```

Test ook een naam van één woord en een naam van twee woorden. `nextLine()` leest de hele regel, dus ook de spatie in een naam van twee woorden.

## Wat is een methodeaanroep?

Een **methodeaanroep** is een opdracht waarmee je een bestaande methode gebruikt. Je herkent een methode vaak aan de haakjes achter de naam.

- `invoer.nextLine()` leest een regel tekst en **geeft een waarde terug**. Die waarde slaan we op in `naam`.
- `System.out.println("Hallo " + naam + "!")` **krijgt een waarde mee** tussen de haakjes en toont die op het scherm. We gebruiken hier de methode om iets te tonen.

Je gebruikt bestaande methodes; je maakt in deze les nog geen eigen methodes.

## Aanpassen: verander de vraag en begroeting

Werk verder in `PuntenApp.java` en voer het programma na elke aanpassing opnieuw uit.

1. Verander de vraag bijvoorbeeld in `Wat is je spelersnaam?`.
2. Verander de begroeting. Laat het programma bijvoorbeeld zeggen: `Welkom bij het spel, [naam]!`.
3. Test opnieuw met een naam van één woord en een naam van twee woorden.

## Zelf maken: stel een andere tekstvraag

Pas `PuntenApp.java` aan zodat het programma een andere tekst vraagt, het antwoord opslaat en er een nette zin mee print. Bijvoorbeeld: vraag naar een favoriete kleur en print `Jouw favoriete kleur is ...`.

Controleer voordat je klaar bent:

- Staat er een vraag met `System.out.print(...)`?
- Leest `invoer.nextLine()` het antwoord?
- Slaat een `String`-variabele het antwoord op?
- Gebruik je het antwoord in de uitvoer?

## Verder

Je hebt nu tekst gelezen. De PuntenApp moet straks ook een score kunnen lezen en bewerken. Ga verder naar [Getallen invoeren en gebruiken](input_getallen.md).
