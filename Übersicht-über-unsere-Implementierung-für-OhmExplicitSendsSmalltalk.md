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
`KeywordMessage` | :x: | :x: 
`KeywordMessageArgument` |
`KeywordMessageReceiver ` | :x: | :x: | ja | einelementig
`KeywordMessageSegment` |
`KeywordMessageSend ` | :heavy_check_mark: | :heavy_check_mark: | nein |
`KeywordMethodHeader` |
`KeywordMethodHeaderSegment` |
`KeywordPragma` |
`Literal` |
`LiteralArrayLiteral` |
`LiteralArrayLiteralInLiteralArray` |
`LocalVariableDeclarationList` |
`MessageChain` |
`MethodDeclaration` |
`MethodHeader` |
`MethodReturnOperator` |
`MoreExecutableCode ` |
`NestedExpression` |
`ObjectArrayLiteral` |
`ObjectArrayLiteralElement` |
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