Als Parser für unseren PrettyPrinter nutzen wir [Ohm/S](https://github.com/hpi-swa/Ohm-S).

Ein guter Einstieg ist, sich zunächst einmal anzuschauen, wie ein Parsingergebnis aussieht. Dazu parsen wir zunächst eine kleine Beispielmethode im Workspace.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
```
Jetzt kann man das `matchResult`inspizieren. Mit `matchResult cst` bekommt man den _Concrete Syntax Tree_. Jetzt sieht man den Syntaxbaum, der aufgebaut wurde.

<img src="files/syntaxTree.png" alt="concrete syntax tree" width="300"/>

So kann man hier bereits sehen, dass die Einstiegsregel _MethodDeclaration_ aus _MethodHeader_, _Pragmas_ und _ExecutableCode_ besteht. Dies kann man auch in der Grammatik einsehen.

Die genutzte Grammatik `OhmExplicitSendsSmalltalk` liegt in dem Paket _Ohm-Grammars_. Dort gibt es klassenseitig eine Methode _serializedGrammar_. Dort ist die Grammatik definiert. Wenn man dann zu _MethodDeclaration_ geht sieht man folgendes: <img src="files/grammarMethodDeclaration.png" alt="MethodDeclaration Rule" width="200"/>. Dort ist also zu sehen, dass die _MethodDeclaration_ aus den oben genannten Bestandteilen in dieser Reihenfolge besteht. Dementsprechend sehen wir auch die Kinder von _MethodDeclaration_ im _CST_.

Um so einen _CST_ traversieren zu können, kann man sich einen _evaluator_ erstellen.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
evaluator := OhmExplicitSendsSmalltalk synthesizedAttribute: OPPrinter new.
evaluator value: matchResult
```
Hier erstellen wir also einen neuen _evaluator_. Da `OPPrinter` vom `OhmSourceRewriter` erbt, wird `OhmSynthesizedAttribute >> value:` und von dort dann `OhmAttributes >> value:` ausgewertet. Diese Methoden sind interessant, da sie zeigen, wie der Baum mittels Metaprogramming traversiert wird. Es wird also geschaut, ob es eine Methode gibt, welche den gleichen Namen, wie die Regel hat und die richtige Anzahl an Parametern. Mit _Strg+P_ kann man sich jetzt das Ergebnis ausgeben lassen, was bei der Auswertung des Codes durch den _evaluator_ herauskommt.