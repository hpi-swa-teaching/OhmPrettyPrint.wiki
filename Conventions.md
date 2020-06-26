# Smalltalk
## Testing
- Testklassen werden nach dem Knoten benannt, den sie testen (z.B. `TestFinalStatement` oder `TestExecutableCode`), Ausnahmen sind möglich (z.B. `TestUI`)
- Methodenkategorien richten sich nach den Unterregeln der Knoten (z.B. in der Klasse `Expression`, dort die Kategorien `base`, `operandCascade`, ...)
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
- bei mehreren gleichartigen Knoten wird noch `other` vorangestellt, z.B. `otherPragmas` oder `anotherStatement`
- bei Zeichen wie `#`, `(`, ... nehmen wir als Knotenbezeichnung `Literal` und demnach als Parametername `aLiteral` oder `literals`

## Allgemeine Conventions
- zwischen allen Token (Zeichen, Identifiern, ...) genau ein Leerzeichen
- Tabs zur Einrückung verwenden
- Leerzeile oder Methodenkommentar nach dem Methodenheader
- der Name von allen Messages beginnt mit einem Kleinbuchstaben
- Leerzeilen haben keine Whitespaces
- kein Whitespace am Zeilen und Methodenende
- alle Zeilen des Methodenbodies sind mindestens einen Tab eingerückt

# Git
## Allgemein
- Branches, die in den `dev` gemerged wurden werden gelöscht (sonst viel Müll im Git Browser von Squeak)

## Branchname
Branchnamen sollten dem folgenden Schema folgen: `<type>/<issue-number>-<short-description>`, z.B. `feature/03-blank-line-method-title`. Der `type` ist entweder `feature`, `refactoring` oder `bugfix`. Falls die Issuenummer kleiner `10` ist, wird eine `0` vorangestellt. Das Thema der geplanten Änderung sollte in wenig Worten (2 bis 4) zusammengefasst werden, wobei die Worte mit `-` getrennt werden und klein geschrieben werden. Branchnamen werden in Englisch verfasst.

## Commit Message
Eine Commit Message sollte niemals beschreiben, wie etwas implementiert wurde (`git diff` ist dafür völlig ausreichend), sondern sollte sich darauf fokussieren, was die Änderung ist und warum diese eingeführt wird. Eine Commit Message besteht aus zwei Teilen: Subject und Body. Commit Messages werden in Englisch verfasst.

### Subject
- das Subject sollte immer folgenden Satz vervollständigen ('Imperative Mood'): If applied, this commit will `subject`
- maximal 50 Zeichen lang
- startet mit einem Großbuchstaben
- kein Punkt am Ende des Subjects
- fasst die Änderung kurz zusammen

## Body
- optional
- durch eine Leerzeile abgetrennt
- nach 72 Zeichen einen Zeilen umbruch -> rechteckige Form

Für weitere Informationen und Beispiele ist [dieser Blogpost](https://chris.beams.io/posts/git-commit/) empfehlenswert.

# GitHub
## Issues / PRs
- Titel startet mit Großbuchstaben
- Titel enthält Beschreibung des Themas mit wenigen Worten (ähnlich zum Branchnamen, aber auch ein paar Worte mehr möglich)
- Label für `user story` / `bug` / `refactoring` hinzufügen
- sowohl Titel als auch Body in Deutsch

## Body von PRs
- durch `closes #<issue>` das entsprechende Issue referenzieren
- falls nötig kurze Beschreibung, warum diese Änderung vollzogen werden sollte (der Verweis auf das Issue sollte in den meisten Fällen reichen)

## Body von Issues
- `user story`: Inhalt der entsprechenden Karte aus dem User-Story-Board
- `bug`: kurze Beschreibung des Bugs
- `refactoring`: kurze Beschreibung, welcher Code überarbeitet werden soll und warum dies erforderlich ist