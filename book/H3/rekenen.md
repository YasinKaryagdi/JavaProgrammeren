# Rekenen in Java

In `7 + 2` is `+` de **operator**: die bepaalt de bewerking. `7` en `2` zijn de **operanden**: de waarden waarmee je rekent. Een operand kan ook een variabele zijn.

## Rekenoperatoren

| Operator | Betekenis | Java-voorbeeld | Uitkomst |
|---|---|---|---|
| `+` | Optellen | `7 + 2` | `9` |
| `-` | Aftrekken | `7 - 2` | `5` |
| `*` | Vermenigvuldigen | `7 * 2` | `14` |
| `/` | Delen met gehele operanden | `7 / 2` | `3` |
| `/` | Delen met een decimale operand | `7 / 2.0` | `3.5` |
| `%` | Rest bij deling | `7 % 2` | `1` |

## Let op bij delen

Zijn beide operanden gehele getallen, oftewel variabelen van type `int`? Dan geeft `/` een gehele uitkomst. Het decimale deel wordt verwijderd richting de nul. Het wordt dus niet afgerond. Bijvoorbeeld `5 / 2` geeft als uitkomst `2` i.p.v. `2.5`.

Wil je dit niet gebruik dan een double! Gebruik bijvoorbeeld `2.0` in plaats van `2` om met decimalen te delen.


## Volle doosjes en wat overblijft

Hier is een kleine voorbeeld. Je hebt 34 eieren. In een doosje passen 6 eieren. Dit fragment hoort binnen `main`:

```java
int eieren = 34;
int doosjes = eieren / 6;
int over = eieren % 6;

System.out.println("Volle doosjes: " + doosjes);
System.out.println("Eieren over: " + over);
```

De uitvoer is:

```text
Volle doosjes: 5
Eieren over: 4
```

## Haakjes bepalen de rekenvolgorde

Vermenigvuldigen gaat vóór optellen: `2 + 3 * 4` geeft `14`. Met haakjes laat je de optelling eerst uitvoeren: `(2 + 3) * 4` geeft `20`.
