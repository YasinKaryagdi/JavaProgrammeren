# Vergelijkingen combineren

Een vergelijking is een **boolean-expressie**: de uitkomst is `true` of `false`. Met logische operatoren kun je boolean-expressies combineren of een uitkomst omkeren. De uitkomst is weer `true` of `false`. Je kunt die uitkomst opslaan of de expressie als **voorwaarde** van een **vertakking** (if) gebruiken.

| Betekenis | Operator | Wanneer is de uitkomst `true`? |
|---|---|---|
| AND: en | `&&`  | Beide invoeren zijn `true`. |
| OR: of | `\|\|`  | Minstens één invoer is `true`. |
| XOR: exclusieve of | `^`  | De invoeren verschillen: precies één is `true`. |
| NOT: niet | `!`  | De invoer is `false`. NOT keert een boolean om. |

## Twee vergelijkingen in één voorwaarde

Dit fragment hoort binnen `main`:

```java
int getal1 = 5;
int getal2 = 8;
int getal3 = 12;

boolean eersteIsKleinste = (getal1 <= getal2) && (getal1 <= getal3);
System.out.println(eersteIsKleinste);
```

De uitvoer is:

```text
true
```

Beide expressies zijn waar: `5` is kleiner dan of gelijk aan zowel `8`, als `12`. Daarom is ook de gecombineerde expressie waar.

De haakjes maken duidelijk welke expressies je combineert. Je kunt de hele expressie ook rechtstreeks tussen de haakjes van een `if` zetten.

## Een boolean omkeren

`!eersteIsKleinste` betekent: ‘het eerste getal is **niet** het kleinste’. In dit voorbeeld is die uitkomst `false`.
