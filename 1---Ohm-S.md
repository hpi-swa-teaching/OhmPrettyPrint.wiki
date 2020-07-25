Als Parser für unseren PrettyPrinter nutzen wir [Ohm/S](https://github.com/hpi-swa/Ohm-S).

Hier ein kleiner Einstieg in die, aus unserer Sicht für OmegaPrint, relevantesten Details.

### Parsen
Ein guter Einstieg ist, sich zunächst einmal anzuschauen, wie ein Parsingergebnis aussieht. Dazu parsen wir zunächst eine kleine Beispielmethode im Workspace.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
```
Jetzt kann man das `matchResult`inspizieren. Mit `matchResult cst` bekommt man den _Concrete Syntax Tree_. Jetzt sieht man den Syntaxbaum, der aufgebaut wurde.

<img src="files/syntaxTree.png" alt="concrete syntax tree" width="300"/>

So kann man hier bereits sehen, dass die Einstiegsregel _MethodDeclaration_ aus _MethodHeader_, _Pragmas_ und _ExecutableCode_ besteht. Dies kann man auch in der Grammatik einsehen.

Die genutzte Grammatik `OhmExplicitSendsSmalltalk` liegt in dem Paket _Ohm-Grammars_. Dort gibt es klassenseitig eine Methode `OhmExplicitSendsSmalltalk >> serializedGrammar`. Dort ist die Grammatik definiert. Wenn man dann zu _MethodDeclaration_ geht sieht man folgendes: <img src="files/grammarMethodDeclaration.png" alt="MethodDeclaration Rule" width="200"/>. Dort ist also zu sehen, dass die _MethodDeclaration_ aus den oben genannten Bestandteilen in dieser Reihenfolge besteht. Dementsprechend sehen wir auch die Kinder von _MethodDeclaration_ im _CST_. Es ist immer wieder nützlich sich den _CST_ anzuschauen, um herauszufinden, wozu einzelne Bestandteile geparsed werden.

### Auswertung eines Parsing-Ergebnisses
Um so einen _CST_ traversieren zu können, kann man sich einen _evaluator_ erstellen.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
evaluator := OhmExplicitSendsSmalltalk synthesizedAttribute: OPPrinter new.
evaluator value: matchResult
```
Hier erstellen wir also einen neuen _evaluator_. Da `OPPrinter` vom `OhmSourceRewriter` erbt, wird `OhmSynthesizedAttribute >> value:` und von dort dann `OhmAttributes >> value:` ausgewertet. Diese Methoden sind interessant, da sie zeigen, wie der Baum mittels Metaprogramming traversiert wird. Es wird also geschaut, ob es eine Methode gibt, welche den gleichen Namen, wie die Regel hat und die richtige Anzahl an Parametern. Mit _Strg+P_ kann man sich jetzt das Ergebnis ausgeben lassen, was bei der Auswertung des Codes durch den _evaluator_ herauskommt.

### Grammatik
Wir benutzen die Grammatik `OhmExplicitSendsSmalltalk`. Einen kleinen Einblick darin habt ihr bereits weiter oben bekommen. Diese Grammatik findet ihr im Paket _Ohm-Grammars_. Klassenseitig gibt es dann die Methode `OhmExplicitSendsSmalltalk >> serializedGrammar`. Dort findet man also die Grammatik.
Dazu schauen wir uns einmal die Regel _UnaryMessageSend_ an.
<img src="files/grammarUnaryMessageSend.png" alt="UnaryMessageSend Rule" width="200"/>

    - `|` bedeutet "Oder". Ein _UnaryMessageSend_ besteht also aus einem _UnaryMessageReceiver_ und einer _UnaryMessage_ oder aus einem _Operand_.
    - Weiterhin sind diese beiden Fälle benannt: Es gibt also den Fall: *UnaryMessageSend_message* und den Fall UnaryMessageSend_base*

    - Weitere wichtige Sonderzeichen sind `~`für "nicht", `?` für optional, `+` für mindestens einmal und `*` für 0 bis beliebig of vorhanden.