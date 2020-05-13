kleine Regelnamen: lexikalische Regel (die Grundbausteine)
grosse Regelnamen: syntaktische Regel (zerlegbare Knoten)

Workspace:
cst := OhmExplicitSendsSmalltalk match: '2 + 3' startingFrom: #Expression.
evaluator := OhmExplicitSendsSmalltalk semanticAction: OhmPrint new.
evaluator value: cst.

Klasse:
OhmSemanticAction subclass: #OhmPrint