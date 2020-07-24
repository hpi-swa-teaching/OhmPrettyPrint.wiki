Als Parser für unseren PrettyPrinter nutzen wir [Ohm/S](https://github.com/hpi-swa/Ohm-S).

Ein guter Einstieg ist, sich zunächst einmal anzuschauen, wie ein Parsingergebnis aussieht. Dazu parsen wir zunächst eine kleine Beispielmethode im Workspace.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
```
Jetzt kann man das `matchResult`inspizieren. Mit `matchResult cst` bekommt man den _Concrete Syntax Tree_. Jetzt sieht man den Syntaxbaum, der aufgebaut wurde.

![Picture of Syntax tree](files/syntaxTree.png "concrete syntax tree" =100x)

So kann man hier bereits sehen, dass die Einstiegsregel _MethodDeclaration_ aus _MethodHeader_, _Pragmas_ und _ExecutableCode_ besteht. Dies kann man auch in der Grammatik einsehen.

Die genutzte Grammatik `OhmExplicitSendsSmalltalk` liegt in dem Paket _Ohm-Grammars_. Dort gibt es klassenseitig eine Methode _serializedGrammar_. Dort ist die Grammatik definiert. Wenn man dann zu _MethodDeclaration_ geht sieht man folgendes: ![Picture of MethodDeclaration rule](files/grammarMethodDeclaration.png "Rule of MethodDeclaration"). Dort ist also zu sehen, dass die _MethodDeclaration_ aus den oben genannten Bestandteilen in dieser Reihenfolge besteht. Dementsprechend sehen wir auch die Kinder von _MethodDeclaration_ im _CST_.

