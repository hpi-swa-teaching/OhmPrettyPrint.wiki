Hier wollen wir die Frage klären, wie wir [Ohm/S](https://github.com/hpi-swa/Ohm-S) für OmegaPrint nutzen.

2020 bauen wir auf [diesem Ohm/S Fork](https://github.com/felixauringer/Ohm-S/tree/swt-submission) auf.

### Einbettung in den Browser
Mittels des OPUserInterface fügen wir über die `contentsSymbolQuints` einen Button in den Browser hinzu. Dafür gibt es Extension-Methods im CodeHolder. Zum Beispiel die Methode `CodeHolder >> sourceStringPrettifiedAndDiffed`, indem OPPrinter als möglicher PrettyPrinter hinzugefügt wird. Auch im `MessageSet` sind einige Extension-Methods, welche unter anderem dafür sorgen, dass dort auch der Code, wenn man nach Methoden im Image sucht, auch gehighlightet wird.

### Interface für den Browser
Wie man mit [Ohm/S](https://github.com/hpi-swa/Ohm-S) eine Methode parsed, habt ihr bereits in [1 Ohm S](https://github.com/hpi-swa-teaching/OhmPrettyPrint/wiki/1---Ohm-S) gesehen. Die Klasse _OPPrinter_ bietet dem Browser das Interface `OPPrinter >> format:in:notifying:`. Dort bekommen wir den String und in `OPPrinter >> evaluate:startingFrom:` findet ihr die bereits bekannten Methodenaufrufe des Parsings. Nachdem wir das _MatchResult_ haben, rufen wir auf dem _evaluator_ `value:` auf. Dort wertet dann ein _OPSourceRewriter_ den übergebenen CST aus. Dieser SourceRewriter benötigt dazu einen _OPCommentExtractor_. Der SourceRewriter die Klasse, welche mittels Ohm diesen Baum traversiert. So bietet der _OPPrinter_ das Interface und der _OPSourceRewriter_ kann CSTs mithilfe des _OPCommentExtractor_ s auswerten.

### Visitor
In Ohm ist ein impliziter Visitor implementiert. Dieser ist nicht so leicht zu finden, wird aber durch die Methode `value:` aufgerufen. Wenn ihr dabei euch die Methode `OhmAttributes >> value:` anschaut, seht ihr, dass unter anderem geschaut wird, ob es in der gerade genutzen Evaluatorklasse eine Methode gibt, deren Name genau zu dem der Regel passt.

Daher kommt es, dass in der _OPSourceRewriter_-Klasse so viele großgeschriebene Methoden ohne Sender sind. Diese Methoden müssen also genau den Methodennamen haben, wie ihre zugehörige Regel. Weiterhin müssen sie passend viele Argumente nehmen. Mittels `perform:withArguments:` wird die entsprechende Regel (wenn vorhanden) aufgerufen.

Um das genauer zu verstehen, schauen wir uns die Regel _NestedExpression_ an.
```smalltalk
NestedExpression =
    "(" Statement ")"
```
Dabei sehen wir, dass diese Regel drei Bestandteile hat. Eine _NestedExpression_ besteht also aus eine öffnenden Klammer, einem Statement und einer schließenden Klammer. Wir möchten jetzt definieren, dass nach einer öffnenden und vor einer schließenden Klammer kein Leerzeichen sein soll. Daher schreiben wir eine Methode, welche genau den Namen "NestedExpression" hat und außer sich selbst noch 3 Argumente nimmt.
```smalltalk
OPPrinter >> NestedExpression: aNode with: aTerminal and: aStatement and: anotherTerminal

    ^ '(' , (self value: aStatement) , ')'
```
_aTerminal_ und _anotherTerminal_ sollten hier also auch bereits die Klammern enthalten, während wir in _aStatement_ das Statement zwischen den Klammern übergeben bekommen. Da wir allerdings wissen, dass eine _NestedExpression_ Klammern hat, können wir diese auch explizit setzen. So geben wir jetzt also explizit an, dass es keine Leerzeichen geben soll. Dann werten wir das _Statement_ zwischen den Klammern rekursiv mittels _value:_ aus.

### Spezielle Regeln:
Wenn in der Methode `OhmAttributes >> value:` keine Methode mit passender Signatur gefunden wird, wird eine von 3 speziellen Regeln aufgerufen. Dies passiert in der Methode `OhmAttributes >> tryToUseSpecialAttributesFor:asMessage:on:`. Die entsprechenden Methoden werden in den folgenden drei Abschnitten erklärt und auch in dieser Reihenfolge überprüft. Falls keine dieser Methoden gültig ist, wird ein Fehler geworfen.

#### terminalExpression
_terminalExpression_ sind Knoten, die genau ein Zeichen enthalten. Hier nutzen wir wieder die Implementierung von _OhmSourceRewriter_, die einfach dieses Zeichen zurückgibt.

#### listExpression
_listExpression_ sind Knoten im CST mit denen Wiederholungen (`*` und `+`) abgebildet werden können. Sie enthalten immer eine Liste von gleichartigen Knoten. Wir nutzen die _listExpression_ von _OhmSourceRewriter_, welche alle Listen abdeckt, deren Kinder direkt aneinander gehängt werden (Elternknoten ist lexikalischer Knoten) oder durch Leerzeichen abgetrennt werden (Elternknoten ist syntaktischer Knoten).

#### defaultExpression
Nicht für jede Regel in der Grammatik haben wir so eine zugehörige Methode implementiert. Damit diese dennoch ausgewertet werden können, gibt es allerdings die _defaultExpression:_. Von dieser gibt es verschiedene Versionen wie beispielsweise `OhmSourceRewriter >> defaultExpression:` oder `OhmConservativeSourceRewriter >> defaultExpression:`. Diese ist sehr nützlich, da man so nicht gezwungen ist jede Regel von Anfang an zu implementieren oder auch einfache Auswertungen übernimmt, die nicht speziell formatiert werden müssen. Wir haben uns mittlerweile eine eigene _defaultExpression_ geschrieben, mit der wir praktisch alle lexikalischen Regeln und die syntaktischen Regeln, deren Kinder durch Leerzeichen voneinander getrennt sein sollen, formatieren können.

### Der OhmSmalltalkSourceRewriter
Vielleicht habt ihr ihn ja bereits gefunden: den _OhmSmalltalkSourceRewriter_. Er liegt im Paket _OhmSemantics_ und vom Namen her klingt das erstmal sehr hilfreich und vielversprechend. Dennoch haben wir dann im Laufe der Zeit festgestellt, dass wir alle Methoden, die dieser Rewriter hat, selbst anders implementiert haben und daher erbt _OPPrinter_ vom _OhmSourceRewriter_.

Um gegebenenfalls Leerzeilen und Kommentare aus dem Quellcode zu übernehmen, haben wir zwischenzeitlich auch überlegt, ob die _defaultExpression:_ des _OhmConservativeSourceRewriter_ s weniger viel kaputt macht, aber das hatte nicht geholfen.

### Kommentare und Leerzeichen
Wie bereits kurz erwähnt, tauchen keine Leerzeichen und Kommentare im _CST_ auf. Wenn man allerdings eine Methode nur formatieren möchte, ohne sie zu sehr zu verändern, ist das offensichtlich ein Problem. Es gibt zu jedem Knoten das Intervall und man hat weiterhin Zugriff auf den Eingangsstream, sodass man theoretisch bereits darüber Kommentare zurückrechnen könnte. Dies ist jedoch nicht so einfach wie gedacht. Eine [Diskussion](https://github.com/hpi-swa/Ohm-S/issues/47) zu der Entwicklung findet ihr in den Issues von Ohm/S.

Mit der Methode `OhmNode >> skippedSpacesNodes` kann man sich _OhmNodes_ zurückgeben lassen, welche dann wieder mit _value:_ traversiert werden können. Diese _OhmNodes_ enhalten somit alle spaces und comments, welche vor diesem Knoten liegen, auf welchem wir die Methode aufrufen.

Um dies bei jedem Knoten machen zu können, haben wir eine eigene _value:_-Methode implementiert.