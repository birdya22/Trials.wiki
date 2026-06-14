#Code Coverage Differences by Element

## Notes on changes from Saxon 12.9 to Saxon 13.0 in the standard `-T` XSpec trace output, using the XSpec coverage tests.
This section lists the differences by element.

## text()
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xsl-if-01 | 18 | u to h | |
## xsl:apply-imports
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
## xsl:choose
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
### xsl:fork
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xls-fork-01 | ?? | h to m | N/A |
## xsl:if
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
## xsl:merge
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
## xsl:next-match
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
## xsl:sequence
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| text-node-01.xsl | 37 | h to m | TVT with variable |
| xsl:evaluate-01 | 42 | h to u | @select, no sequence constructor |


## xsl:text
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| text-node-01.xsl | 34 | h to m | TVT with variable |

## xsl:value-of
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| text-node-01.xsl | 40 | h to m | TVT with variable |
| xsl-evaluate-01 | 29 | h to m | No attributes, sequence constructor |
| xsl-fallback-01 | ?? | h to m | No attributes, sequence constructor |

## xsl:variable
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xsl-evaluate-01 | 37 | h to m | @name, sequence constructor |
| xsl-evaluate-01 | 52 | h to m | @name, sequence constructor |
| xsl-for-each-group-01 | 15 | h to m | @name, @as, sequence constructor |

## xsl:with-param
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |


## text() nodes
`text-node-01.xsl` coverage goes from 34/0/0 hit/missed/unknown to 28/6/0.
The missed elements are:
- `xsl:text` with TVT containing variable (line 34)
- `xsl:sequence` with TVT containing variable (line 37)
- `xsl:value-of` with TVT containing variable (line 40)
In 13.0 the column numbers of the trace are all '2', but they were sensible in 12.9.

Possibly fix by amending `getLocation` in `XSLTCoverageTraceListener`.


## xsl:choose
23/20/18 to 14/29/18.   
- There are 9 `xsl:choose` elements in `xsl-choose-01.xsl`. They are all a child of a literal element.   
- `xsl-variable-01.xsl` has 1 `xsl:choose` that is traced on the first child. Child of `xsl:template` following `xsl:variable`.   
- 12.9 - traced on the node   
13.0 - traced on descendant   


# xsl:evaluate
39/2/0 to 36/5/1.    
- 'xsl:value-of` line 29 goes from hit to missed (not traced in 13.0, was text in 12.9).  Sequence constructor and no attributes.     
- `xsl:variable` line 37 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.    
- `xsl:sequence` line 42 goes from hit to unknown (not traced in 13.0, was Literal in 12.9). @select and no sequence constructor.     
- `xsl:variable` line 52 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.    

## xsl:fallback
19/7/8 to 18/8/8   
- 'xsl:value-of` goes from hit to missed (not traced in 13.0, was text in 12.9). Sequence constructor and no attributes. 

## xsl:for-each-group
9/0/1 to 8/1/1
- `xsl:variable` on line 15 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 

## xsl:fork
9/0/0 to 8/1/0   
- `xsl:fork` goes from hit to missed. Is traced on grandchild (child is untraced `xsl:sequence`).   

## xsl:if
9/2/2 to 10/2/1   
- text() line 18 node goes from unknown to hit (is now traced).    

## xsl:map
51/0/16 to 46/5/16
- `xsl:variable` on line 30 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 49 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 57 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 63 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 67 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 

## xsl:merge
25/9/1 to 17/18/0   
- `xsl:variable` on line 9 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:variable` on line 14 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:merge` on line 20 goes from hit to missed (traced on a descendant in 13.0, on the node in 12.9).    
This make nearly all the descendants go from hit to missed.   

## xsl:next-match
19/0/0 to 17/2/0   
- `xsl:next-match` on line 27 goes from hit to missed (traced on a descendant in 13.0, on the node in 12.9). Has sequence constructor.  
- `xsl:with-param` on line 28 goes from hit to missed. text() node was traced in 12.9 but with `xsl:param` column number so `xsl:param` was hit. In 13.0 the text() node column number is at the end of the text, so `xsl:param` appears not to be hit.   

`xsl:next-match` on line 26 with no sequence constructor is traced in 13.0.

## xsl:param (02)
200/29/40 to 216/31/22   
- 18 text nodes are hit in 13.0 going from unknown to hit.
- `xsl:if` line 149 goes from hit to missed - needs more investigation
- `xsl:if` line 188 goes from hit to missed - needs more investigation
 
## xsl:perform-sort
12/0/2 to 10/2/2
- `xsl:variable` on line 10 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:variable` on line 21 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as.   

## xsl:sort
43/21/19 to 42/22/19
- `xsl:variable` on line 79 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
 
## xsl:value-of
8/0/0 to 7/1/0   
- `xsl:value-of` on line 14 goes from hit to missed (not traced in 13.0, was textin 12.9). No attributes and sequence constructor.   

## xsl:variable
42/24/0 to 39/27/0   
- `xsl:variable` on line 33 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  No Sequence constructor with @name and @select.   
- `xsl:variable` on line 34 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:variable` on line 38 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as.   

## xsl:with-param
56/16/0 to 51/21/0   
- `xsl:variable` on line 45 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:apply-imports` on line 97 goes from hit to missed. No longer traced on the node, but traced on a descendant. Sequence constructor. 
Its `xsl:with-param` also goes from hit to missed.   
- `xsl:next-match` on line 197 goes from hit to missed. No longer traced on the node, but traced on a descendant. Sequence constructor.   
Its `xsl:with-param` also goes from hit to missed.   

