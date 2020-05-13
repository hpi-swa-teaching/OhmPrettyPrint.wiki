## Ohm
Ohm baut keinen AbstractSyntaxTree auf sondern einen ConcreteSyntaxTree und dort steht expliziter drin, was der Code war

In jeder OhmGrammer ist bereits eine Instanz drin und wir müssen die nicht extra instanziieren
    `OhmExplicitSendsSmalltalk match: '2 + 3 * 5' startingFrom: #Expression`

kleine Regelnamen: lexikalische Regel (die Grundbausteine)
grosse Regelnamen: syntaktische Regel (zerlegbare Knoten)

### Workspace:
    cst := OhmExplicitSendsSmalltalk match: '2 + 3' startingFrom: #Expression.
    evaluator := OhmExplicitSendsSmalltalk semanticAction: OhmPrint new.
    evaluator value: cst.

Klasse:
`OhmSemanticAction subclass: #OhmPrint`


### SemanticAction
es ist möglich SemanticActions bei der Grammar anzumelden, können dann den cst quasi "interpretieren"
    `OhmSmalltalk semanticAction: OhmSmalltalkEvaluator new`

### Visitor
- in Ohm sind bereits Visitor drin
- daher kann ich vom Evaluator die Methode `value:` aufrufen und bekomme die Auswertung des cst
-  `evaluator value: cst`

- Beginn bei startingRule
    StartingRule: aNode value: aChild
        ^self value: aChild
    
    AddExpPlus (Geschrieben wie Regel): aNode leftExp: leftChild with: x rightExp: rightChild
        | leftResult rightResult |
        leftResult := self value: leftChild.
        rightResult := self value: rightChild.
        ^ leftResult + rightResult

-zugehörige Regel in der Grammatik
    AddExp:
        leftChild '+' rightChild --plus
        | differentRule

    number: aNode with: aChild
        ^ aChild interval contents asNumber

- das Intervall gibt an in welchem Interval die Kinder liegen
- contents gibt uns den Inhalt dieses Intervalls

Für alle relevanten Regeln eine Methode angeben, wie dieser Knoten ausgewertet werden soll

### Whitespaces
Ohm skipped Whitespaces
lässt sich über Intervalle der Knoten aber zurückrechnen --> Leerzeilen, die mit Intent gesetzt wurden

### verschiedene Grammatiken im Image
OhmExplicitSendsSmalltalk langsamer als OhmSmalltalk, aber Message sends sind expliziter aufgeführt<br/>
OhmExplicitSendsSmalltalk baut anderen Baum auf --> legen uns fest wenn wir<br/>