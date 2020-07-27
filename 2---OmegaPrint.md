Hier wollen wir die Frage klären, wie wir [Ohm/S](https://github.com/hpi-swa/Ohm-S) für OmegaPrint nutzen.

### Interface für den Browser
Wie man mit [Ohm/S](https://github.com/hpi-swa/Ohm-S) eine Methode parsed, habt ihr bereits in [1 Ohm S](https://github.com/hpi-swa-teaching/OhmPrettyPrint/wiki/1---Ohm-S) gesehen. Die Klasse _OPPrinter_ bietet dem Browser das Interface `OPPrinter >> format:in:notifying:`. Dort bekommen wir den String und in `OPPrinter >> evaluate:startingFrom:` findet ihr die bereits bekannten Methodenaufrufe des Parsings. Nachdem wir das _MatchResult_ haben, rufen wir auf dem _evaluator_ `value:` auf.

### Visitor
In Ohm ist ein implizieter Visitor implementiert. Dieser ist nicht so leicht zu finden, wird aber durch die Methode `value:` aufgerufen. Wenn ihr dabei euch die Methode `OhmAttributes >> value:` anschaut, sehr ihr, dass unter anderem geschaut wird, ob es in der gerade genutzen Evaluatorklasse eine Methode gibt, deren Name genau zu dem der Regel passt.

Daher kommt es, dass in der _OPPrinter_-Klasse so viele großgeschriebene Methoden ohne Sender sind. Diese Methoden müssen also genau den Methodennamen haben, wie ihre zugehörige Regel. Weiterhin müssen sie passend viele Argumente nehmen. Mittels `perform:withArguments:` wird die entsprechende Regel (wenn vorhanden) aufgerufen.

Um das genauer zu verstehen, schauen wir uns die Regel _NestedExpression_ an.
```smalltalk
NestedExpression =
    "(" Statement ")"
```
Dabei sehen wir, dass diese Regel drei Bestandteile hat. Eine _NestedExpression_ besteht also aus eine öffnenden Klammer, einem Statement und einer schließenden Klammer. Wir möchten jetzt definieren, dass nach einer öffnenden und vor einer schließenden Klammer kein Leerzeichen sein soll. Daher schreiben wir eine Methode, welche genau den Namen "NestedExpression" hat und außer sich selbst noch 3 Argumente nimmt.
**sollen wir lieber sowas wie MethodDeclaration und dann die Methode des OhmSmalltalkSourceRewriters nehmen, weil diese sich gut liest?**
```smalltalk
OPPrinter >> NestedExpression: aNode with: aLiteral and: aStatement and: anotherLiteral

    ^ '(' , (self value: aStatement) , ')'
```
So geben wir jetzt also explizit an, dass es keine Leerzeichen geben soll. Dann werten wir das _Statement_ zwischen den Klammern rekursiv mittels _value:_ aus.

### defaultExpression:
Nicht für jede Regel in der Grammatik haben wir so eine zugehörige Methode implementiert. Damit diese dennoch ausgewertet werden können, gibt es allerdings die _defaultExpression:_. Von dieser gibt es verschiedene Versionen wie beispielsweise `OhmSourceRewriter >> defaultExpression:` oder `OhmConservativeSourceRewriter >> defaultExpression:`. Diese ist sehr nützlich, da man so nicht gezwungen ist jede Regel von Anfang an zu implementieren oder auch einfache Auswertungen übernimmt, die nicht speziell formatiert werden müssen.

Dennoch kann es passieren, dass durch die am Ende aufgerufene Methode _withBlanksTrimmed_ gegebenenfalls bereits gesetzte Leerzeichen wieder entfernt werden und wenn dies nicht gerufen wird zu viele gesetzt werden.


Ideen:
- Visitor und wie sieht eine Methode aus mit zugehöriger Regel
- kurz was zu spaces schreiben
- warum nehmen wir nicht mehr den OhmSmalltalkSourceRewriter

Außerdem noch kurz einführen wie wir Tests schreiben um dann auf die Conventions verweisen zu können