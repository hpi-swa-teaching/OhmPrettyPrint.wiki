# Syntaktische Regeln

**Regelname** | **Implementiert?** | **Tests?** | **TpL** | **Besonderheiten**
:-------------|:------------------:|:----------:|:-------:|:------------------
`ArrayLiteral` | :x: | :x: | ja | `oder` mit einelementigen Optionen
`AssignmentOperation` | :x: | :heavy_check_mark: | ja |
`BinaryMessage` | :x: | :heavy_check_mark: | ja |
`BinaryMessageArgument` | :x: | :x: | ja | einelementig
`BinaryMessageReceiver` | :x: | :x: | ja | `oder` mit einelementigen Optionen
`BinaryMessageSend` | :x: | :heavy_check_mark: | ja |
`BinaryMethodHeader` | :x: | :heavy_check_mark: | ja |
`BlockArguments` | :x: | :heavy_check_mark: | ja |
`BlockLiteral_normal` | :heavy_check_mark: | :heavy_check_mark: | nein |
`BlockLiteral_specialEmpty` | :x: | :heavy_check_mark: | ja |
`ByteArrayLiteral` | :heavy_check_mark: | :heavy_check_mark: | nein |
`CascadedMessages` | :heavy_check_mark: | :heavy_check_mark: | nein |
`ExecutableCode` | :heavy_check_mark: | :heavy_check_mark: | nein |
`Expression_base` | :x: | :x: | ja | einelementig
`Expression_binaryCascade` | :heavy_check_mark: | :heavy_check_mark: | nein |
`Expression_operandCascade` | :heavy_check_mark: | :heavy_check_mark: | nein |
`Expression_unaryCascade` | :heavy_check_mark: | :heavy_check_mark: | nein |
`FinalStatement` | :heavy_check_mark: | :heavy_check_mark: | nein |
`KeywordMessage` | :x: | :x: | nein | siehe Issue #143
`KeywordMessageArgument` | :x | :x | ja | einelementig
`KeywordMessageReceiver ` | :x: | :x: | ja | einelementig
`KeywordMessageSegment` | :x | :heavy_check_mark: | ja |
`KeywordMessageSend ` | :heavy_check_mark: | :heavy_check_mark: | nein |
`KeywordMethodHeader` | :x: | :heavy_check_mark: | ja |
`KeywordMethodHeaderSegment` | :x: | :heavy_check_mark: | ja |
`KeywordPragma` | :x: | :heavy_check_mark: | ja |
`Literal` | :x: | :x: | ja | einelementig
`LiteralArrayLiteral` | :heavy_check_mark: | :heavy_check_mark: | nein |
`LiteralArrayLiteralInLiteralArray` | :heavy_check_mark: | :heavy_check_mark: | nein |
`LocalVariableDeclarationList` | :x: | :heavy_check_mark: | ja |
`MessageChain` | :x: | :x: | ja | `oder` mit einelementigen Optionen |
`MethodDeclaration` | :heavy_check_mark: | :heavy_check_mark: | nein |
`MethodHeader` | :x: | :x: | ja | `oder` mit einelementigen Optionen |
`MethodReturnOperator` | :x: | :x: | ja | einelementig |
`MoreExecutableCode ` | :heavy_check_mark: | :heavy_check_mark: | nein |
`NestedExpression` | :heavy_check_mark: | :heavy_check_mark: | nein |
`ObjectArrayLiteral` | :heavy_check_mark: | :heavy_check_mark: | nein |
`ObjectArrayLiteralElement_finalExpression` | :x: | :heavy_check_mark: | ja | Test inkonsistent, wieso ist der da?
`ObjectArrayLiteralElement_normal` | :heavy_check_mark: | :heavy_check_mark: | nein |
`Operand` |
`Pragma ` |
`Pragmas` |
`PragmaValues` |
`Reference ` |
`Statement` |
`Statements` |
`UnaryMessage` |
`UnaryMessageReceiver` | :x: | :x: | ja | `oder` mit einelementigen Optionen
`UnaryMessageSelector` |
`UnaryMessageSend_base` | :x: | :x: | ja | einelementig
`UnaryMessageSend_message` | :x: | :heavy_check_mark: | ja |
`UnaryMethodHeader` |

# Lexikalische Regeln
**Regelname** | **Implementiert?** | **Tests?** | **Kommentar**
:-------------|:------------------:|:----------:|:--------------
`assignmentOperator` |
`baseNIntegerLiteral` |
`binaryMessageSelector` |
`binarySelectorChar` |
`bindableIdentifier` |
`blockArgument` |
`byteArrayNumber` |
`characterLiteral` |
`comment` |
`constantReference` |
`decimalIntegerLiteral` |
`exponent` |
`floatingPointLiteral` |
`identifier` |
`integerLiteral ` |
`keyword` |
`literalArrayLiteralElement` |
`normalFloatingPointLiteral` |
`numberSigns` |
`pragmaKey` |
`pragmaLiteral` |
`pseudoVariableReference ` |
`radix` |
`radixFloatingPointLiteral` |
`reservedIdentifier` |
`scaledDecimalLiteral` |
`space` |
`stringLiteral` |
`symbolInArrayLiteral` |
`symbolLiteral` |
`unaryPragma` |