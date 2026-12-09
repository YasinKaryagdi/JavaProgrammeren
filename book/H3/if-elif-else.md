# Meer keuzes met if, else if en else

Met `if-else` kies je tussen twee takken. Met **`else if`** kun je meer mogelijkheden toevoegen. Je leest dit als: ‘als …, anders als …, anders’.

## De eerste ware voorwaarde bepaalt de tak

Dit fragment hoort binnen `main`:

```java
int getal1 = 8;

if (getal1 < 0) {
    System.out.println("Het getal is negatief.");
} else if (getal1 < 10) {
    System.out.println("Kleiner dan 10.");
} else if (getal1 < 100) {
    System.out.println("Kleiner dan 100.");
} else {
    System.out.println("100 of groter.");
}
```

De uitvoer is:

```text
Kleiner dan 10.
```

Java controleert de voorwaarden **van boven naar beneden**:

1. `getal1 < 0` is `false`.
2. `getal1 < 10` is `true`: deze tak wordt uitgevoerd.
3. De rest van de keten wordt overgeslagen.

`getal1 < 100` zou ook waar zijn, maar die vergelijking wordt **niet meer uitgevoerd**.

## Onthouden

- Alleen de eerste tak met een ware voorwaarde wordt uitgevoerd.
- Is geen voorwaarde waar? Dan wordt de `else` uitgevoerd.
- Daarna gaat het programma verder met de code na de hele vertakking.
- Bij **losse `if`-statements** kunnen meerdere takken worden uitgevoerd: die vormen geen gezamenlijke keuzeketen.
