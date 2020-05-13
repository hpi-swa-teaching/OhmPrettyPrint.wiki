# Spike Dokumentation

defaultStartRule: nicht auf #ArrayLiteral setzen
sehr tiefen Baum
dürfen nicht zu tief gehen
`smalltalk := OhmGrammar new: OhmSmalltalk serializedGrammar.
match  := (smalltalk match: '#(1+2)').
matchState := match state bindingsStack`

es reicht sogar:
`'match cst'
smalltalk := OhmGrammar new: OhmSmalltalk serializedGrammar.
smalltalk defaultStartRuleName: #Expression.`

`match := (smalltalk match: '5').
tree := match cst`