# Spike Dokumentation

defaultStartRule: nicht auf #ArrayLiteral setzen<br/>
sehr tiefen Baum<br/>
dürfen nicht zu tief gehen, da jede einzelne Ziffer und jeder einzelne Buchstabe einen einzelnen Knoten hat<br/>
    smalltalk := OhmGrammar new: OhmSmalltalk serializedGrammar.
    match  := (smalltalk match: '#(1+2)').
    matchState := match state bindingsStack
--> wir müssen hier den ArrayLiteral '#' zuerst nehmen, da das die `DefaultStartingRule` ist <br/>
--> benötigen gar keine neue Instanz dieser Grammatik - [siehe Patricks Introduction](https://github.com/hpi-swa-teaching/OhmPrettyPrint/wiki/Patricks-Introduction)<br/>

es reicht sogar:
    'match cst'
    smalltalk := OhmGrammar new: OhmSmalltalk serializedGrammar.
    smalltalk defaultStartRuleName: #Expression.

    match := (smalltalk match: '5').
    tree := match cst

