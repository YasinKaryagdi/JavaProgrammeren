# H2 Invoer, uitvoer en keuzes 

In deze lessenreeks bouw je stap voor stap aan `KleinsteGetal`. In deze programma bepalen we de kleinste van twee getallen.

Je begint met twee vaste getallen, leert gebruikersinvoer lezen en onderzoekt hoe er een keuze wordt gemaakt in een programma met `if-else` vertakkingen. Daarna breid je het programma uit zodat het de kleinste van drie getallen bepaalt.

## Dit leer je

Na deze lessen kun je:

- een programma als **black box** bekijken: eerst vaststellen welke invoer erin gaat en welke uitvoer eruit moet komen, zonder eerst de code te bekijken.
- gehele getallen invoeren met `Scanner` en `nextInt()`.
- uitleggen hoe vergelijkingen en `if-else` vertakkingen bepalen welke code wordt uitgevoerd.
- een programma testen, een fout onderzoeken en je code verbeteren.

## Deze hoofdstuk bevat

1. [Black box: focus op invoer en uitvoer](blackbox.md)  
    Je bekijkt het programma eerst als black box: je beschrijft de invoer en voorspelt de gewenste uitvoer zonder naar de code te kijken. Daarna bekijk je het programma en test je je voorspellingen met twee vaste getallen.


2. [Invoer via de Console](input.md)  
   Vervang de vaste getallen door twee getallen die je zelf in de Console typt.

3. [Booleans en keuzes met `if-else`](booleaans_basis.md)  
   Onderzoek hoe vergelijkingen `true` of `false` opleveren en hoe een vertakking daarmee een keuze maakt.

4. [Oefening: het kleinste van drie getallen](oefening_kleinste_van_drie.md)  
   Werk verder in je programma. Lees drie getallen in en breid de vertakking uit.

## Starten in Eclipse

Maak een Java Project aan en noem die `KleinsteGetal`. Maak hierna een Class bestand genaamd `KleinsteGetal`.

Weet je niet meer hoe dit moet? Kijk naar het voorbeeld uit week 1:
1. [Voorbeeld Java project aanmaken](../extra/project_aanmaken.md)
2. [Voorbeeld Class bestand aanmaken](../extra/class_bestand_aanmaken.md).



## Beginprogramma

Dit is het beginprogramma. Het gebruikt twee vaste getallen en print de kleinste waarde. 

Zet de code in `KleinsteGetal.java`. Heb je al een `package`-regel? **Laat die boven de code staan.**

```java
public class KleinsteGetal {
    public static void main(String[] args) {
        int getal1 = 5;
        int getal2 = 8;

        if (getal1 < getal2) {
            System.out.println(getal1);
        } else {
            System.out.println(getal2);
        }
    }
}
```

Sla het bestand op en klik op **Run**. De uitvoer in de Console is:

```text
5
```

> **Let op:** Werk steeds verder in hetzelfde bestand, `KleinsteGetal.java`. 
