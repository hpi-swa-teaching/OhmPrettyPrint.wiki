Als Parser für unseren PrettyPrinter nutzen wir [Ohm/S](https://github.com/hpi-swa/Ohm-S).

Ein guter Einstieg ist, sich zunächst einmal anzuschauen, wie ein Parsingergebnis aussieht. Dazu parsen wir zunächst eine kleine Beispielmethode im Workspace.
```smalltalk
code := 'methodheader statement1. statement2.'
matchResult := OhmExplicitSendsSmalltalk match: code startingFrom: #MethodDeclaration.
```
Jetzt kann man das `matchResult`inspizieren. Mit `matchResult cst` bekommt man den _Concrete Syntax Tree_. Jetzt sieht man den Syntaxbaum, der aufgebaut wurde.

