# Smalltalk
## Testing
Für alle Tests, die die Formatierung von OmegaPrint testen (Ausnahme ist z.B. `TestUI`), ist folgendes zu beachten:
- die Testklassen liegen im Paket `OmegaPrint-Tests`
- Testklassen werden nach dem Knoten benannt, den sie testen (z.B. `TestFinalStatement` oder `TestExecutableCode`), Ausnahmen für gewisse Funktionalität (z.B. `TestComment` für Kommentare) sollten eigentlich vermieden werden und die Tests in die Klassen ihrer Knoten gepackt werden
- Testklassen, die Formatierung testen, erben von `OPTestEvaluator`
- in `startSymbol` steht der Knoten von dem aus die Tests dieser Klasse starten (Klassenname)
- Methodenkategorien richten sich nach den Unterregeln der Knoten (z.B. in der Klasse `Expression`, dort die Kategorien `base`, `operandCascade`, ...)
- `startSymbol` ist in der Kategorie `constants`
- die Standard-Methodenkategorie ist `base`, für Spezialfälle (z.B. Regression-Tests) kann man auch die Kategorie `special cases` nutzen
- der Methodenname beschreibt was wir testen wollen
- der Methodenname ergibt sich durch die Namen der Kinderknoten des aktuell betrachteten Knoten (z.B. Kinder von `BinaryMessage` sind -Selector und -Argument daher heißt der Test `testWithSelectorWithArgument`)
- nur um einen Tab einrücken, auch wenn die Rückgabe an eine lokal zugewiesene Variable geht
```
    result := OPPrinter
        evaluate: '@ 2'
        startingFrom: #BinaryMessage
```
- wir nutzen "with" für Kindknoten, die wir testen und "without" für alle Kindknoten, die optional sind und im Tests nicht abgedeckt werden
- wenn mehrere Dinge drin sind dann ist der Name: `withMultiple...`
- in unseren TestCases setzten wir keine Leerzeichen wenn möglich und setzten Punkte am Ende der Statements

## Methoden für Ohm-Knoten
- Aufbau: `<Knoten>: aNode with: <Node> and: <Node>`
- `<Node>` wird dabei durch den Typ des entsprechenden Knoten ersetzt
- Singular: mit `a` / `an` prefixen, z.B. `aMethodHeader`
- Plural: den Prefix weglassen und kleinschreiben, z.B. `pragmas`
- bei mehreren gleichartigen Knoten wird noch `other` (Plural) oder `another` (Singular) vorangestellt, z.B. `otherPragmas` oder `anotherStatement`
- bei Zeichen wie `#`, `(`, ... nehmen wir als Knotenbezeichnung `Terminal` und demnach als Parametername `aTerminal` oder `terminals`

## Allgemeine Conventions
- zwischen allen Token (Zeichen, Identifiern, ...) genau ein Leerzeichen
- Tabs zur Einrückung verwenden
- Leerzeile nach dem Methodenheader
- der Name von allen Messages beginnt mit einem Kleinbuchstaben
- Leerzeilen haben keine Whitespaces
- kein Whitespace am Zeilen- oder Methodenende
- alle Zeilen des Methodenbodies sind mindestens einen Tab eingerückt
- Formatierung von OmegaPrint verwenden

