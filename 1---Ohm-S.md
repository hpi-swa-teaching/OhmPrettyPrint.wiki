Als Parser für unseren PrettyPrinter nutzen wir [Ohm/S](https://github.com/hpi-swa/Ohm-S).

Hier ein kleiner Einstieg in die, aus unserer Sicht für OmegaPrint, relevantesten Details.

### Parsen
Ein guter Einstieg ist, sich zunächst einmal anzuschauen, wie ein Parsingergebnis aussieht. Dazu parsen wir zunächst eine kleine Beispielmethode im Workspace.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
```
Jetzt kann man das `matchResult` inspizieren. Mit `matchResult cst` bekommt man den _Concrete Syntax Tree (CST)_. So sieht dieser im Anfang dann beispielsweise aus:

<img src="files/syntaxTree.png" alt="concrete syntax tree" width="300"/>

Hier kann man bereits sehen, dass die Einstiegsregel _MethodDeclaration_ aus _MethodHeader_, _Pragmas_ und _ExecutableCode_ besteht. Das wird auch aus der Grammatik ersichtlich.

Die genutzte Grammatik `OhmExplicitSendsSmalltalk` liegt in dem Paket _Ohm-Grammars_. Dort gibt es klassenseitig eine Methode `OhmExplicitSendsSmalltalk >> serializedGrammar`. Wenn man dann zu _MethodDeclaration_ geht, sieht man folgendes: <img src="files/grammarMethodDeclaration.png" alt="MethodDeclaration Rule" width="200"/>. In diesem Bild ist also zu sehen, dass die Regel _MethodDeclaration_ aus den oben genannten Bestandteilen in dieser Reihenfolge besteht. Dementsprechend sehen wir auch die Kinder von _MethodDeclaration_ im _CST_. Es ist immer wieder nützlich sich den _CST_ anzuschauen, um herauszufinden, wozu einzelne Bestandteile geparsed werden.

### Grammatik
Wir benutzen die Grammatik `OhmExplicitSendsSmalltalk`. Einen kleinen Einblick darin habt ihr bereits weiter oben bekommen. Diese Grammatik findet ihr im Paket _Ohm-Grammars_. Klassenseitig gibt es dann die Methode `OhmExplicitSendsSmalltalk >> serializedGrammar`.
Um einen besseren Eindruck für die Grammatik zu bekommen, schauen wir uns einmal die Regel _UnaryMessageSend_ an.
```smalltalk
UnaryMessageSend = 
    UnaryMessageReceiver UnaryMessage -- message
    | Operand -- base
```

- `|` bedeutet "Oder". Ein _UnaryMessageSend_ besteht also aus einem _UnaryMessageReceiver_ und einer _UnaryMessage_ oder aus einem _Operand_.
- Weiterhin sind diese beiden Fälle benannt: Es gibt also den Fall *UnaryMessageSend_message* und den Fall *UnaryMessageSend_base*.

- Weitere wichtige Sonderzeichen sind `~`für "nicht", `?` für optional, `+` für mindestens einmal und `*` für 0 bis beliebig oft vorhanden.

Die bisher betrachteten Regeln sind großgeschrieben, aber weiter unten in der Grammatik findet man auch kleingeschriebene Regeln. Großgeschriebene Regeln sind Syntaktische Regeln, sie lassen sich also in kleinere Bestandteile zerlegen. Währenddessen sind kleingeschriebene Regeln lexikalische Regeln und bilden damit die Grundbausteine der Grammatik.

Eine besondere Regel ist die _spaces_-Regel: Dabei wird die _spaces_-Regel der Übergrammatik mit dem `+=` um _comment_ erweitert. Überall wo in der Grammatik also ein Leerzeichen vorkommt, kann auch ein Kommentar vorkommen. Beim Parsen werden die Leerzeichen allerdings übersprungen und tauchen nicht mit im _CST_ auf. Über die _OhmIntervalle_ und die Methode `OhmNode >> skippedSpacesString` lassen sich einige wiederherstellen.

### Auswertung eines Parsing-Ergebnisses
Um so einen _CST_ traversieren zu können, kann man sich einen _evaluator_ erstellen.
```smalltalk
code := 'methodheader statement1. statement2.'.
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
cst := matchResult cst.
evaluator := OhmExplicitSendsSmalltalk synthesizedAttribute: OPPrinter new.
evaluator value: cst
```
Hier erstellen wir also einen neuen _evaluator_. Der Aufruf von `value` in _OPPrinter_ ruft durch `super value:` die Methode `OhmSynthesizedAttribute >> value:` auf, welche wiederum `OhmAttributes >> value:` aufruft und sich das Ergebnis speichert (Memoization). Die Methoden `OhmAttributes >> value:` ist interessant, da sie zeigt, wie der Baum mittels Metaprogramming traversiert wird. Es wird also geschaut, ob es eine Methode gibt, welche den gleichen Namen, wie die Regel hat und die richtige Anzahl an Parametern. Mit _Strg+P_ kann man sich jetzt das Ergebnis ausgeben lassen, was bei der Auswertung des Codes durch den _evaluator_ herauskommt.

Unsere ersten Eindrücke zu Ohm haben wir während unseres [Spikes](https://github.com/hpi-swa-teaching/OhmPrettyPrint/wiki/Spike) und in den Notizen zu einem [Gespräch mit Patrick](https://github.com/hpi-swa-teaching/OhmPrettyPrint/wiki/Patricks-Introduction) festgehalten.

Ansonsten schaut euch auch die Dokumentation von [Ohm/S](https://github.com/hpi-swa/Ohm-S) und [Ohm/JS](https://github.com/harc/ohm) an.