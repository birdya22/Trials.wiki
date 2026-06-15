# Code Coverage Changes to Support Saxon 13.0

## Summary of Code Coverage Differences
This is a short summary of the differences in code coverage between Saxon 12.9 and 13.0.
- text nodes are traced with a column number for the end of the text
- some elements are always traced on descendant nodes, not the node itself
  - xsl:fork
  - xsl:merge
- some elements are traced on the element itself, or on a descendant node
  - xsl:apply-imports (only if it has a sequence constructor)
  - xsl:choose (sometimes traced on the element and sometimes on descendants)
  - xsl:next-match (only if it has a sequence constructor)
  - xsl:value-of
- some instances of elements are no longer traced at all
  - xsl:variable
- some text nodes are traced with a column number of 2 (indicates the column is within a child node)

## Changes to xslt-code-coverage-by-element.md



## Summary of Suggested Changes
Given that Saxon tracing is different between Saxon 12.9 and 13.0, the rules need to support both versions because XSpec doesn't want coverage with Saxon 13.0 to be good but coverage with Saxon 12.9 get worse because of rule changes.

I was considering separate rules for some elements based on the Saxon version, but decided a better approach would be some new template rules that handle the differences between 12.9 and 13.0 e.g. where the trace can be on the element or a descendant
My preference is to check for trace on the element first, and if not try descendants.

## xslt-code-coverage-by-element.md
## Rules

The following list describes the rules used to determine the coverage status of each node of the stylesheet, as depicted in the coverage report.

- **Trace, Descendant or Miss** - If the trace data has a "hit" element, mark node as a 'hit', If the trace data has a "hit" element for a descendant of this node, then mark this node as a 'hit'. Otherwise, mark this node as 'missed'. This is for elements that are traced on the element or a descendant. If there is not hit then it is missed.


## xsl:apply-imports

|              |                                             |
| --------     | --------------                              |
| CATEGORY     | Instruction                                 |
| PARENT       |                                             |
| CHILDREN     | xsl:with-param                              |
| CONTENT      |                                             |
| TRACE (12.9) | Yes                                         |
| TRACE (13.0) | Yes (on descendant if sequence constructor) |
| RULE         | Use Trace, Descendant or Miss               |

## xsl:choose

|              |                               |
| ------------ | ----------------------------- |
| CATEGORY     | Instruction                   |
| PARENT       |                               |
| CHILDREN     | xsl:otherwise, xsl:when       |
| CONTENT      |                               |
| TRACE (12.9) | Yes                           |
| TRACE (13.0) | On descendant                 |
| RULE         | Use Trace, Descendant or Miss |


## xsl:fork

|              |                                                |
| --------     | ---------------------------------------------- |
| CATEGORY     | Instruction                                    |
| PARENT       |                                                |
| CHILDREN     | xsl:fallback, xsl:for-each-group, xsl:sequence |
| CONTENT      |                                                |
| TRACE (12.9) | Yes                                            |
| TRACE (13.0) | On descendant                                  |
| RULE         | Use Descendant Data                            |

### Comment
xsl:fork always has a sequence constructor so the rule will work for both versions. The alternative is 'Use Trace, Descendant or Miss'.

## xsl:merge

|              |                                                  |
| ------------ | ------------------------------------------------ |
| CATEGORY     | Instruction                                      |
| PARENT       |                                                  |
| CHILDREN     | xsl:fallback, xsl:merge-action, xsl:merge-source |
| CONTENT      |                                                  |
| TRACE (12.9) | Yes                                              |
| TRACE (13.0) | On descendant                                    |
| RULE         | Use Trace, Descendant or Miss                    |

#### Comment

Children of xsl:merge are not traced. However, xsl:merge has a well defined structure where the child elements are always present. Although only the xsl:merge element is traced, the coverage status of its children can be based on the status of the xsl:merge element.
With Saxon 13.0 tracing a descendant of xsl:merge, the xsl:merge-action and xsl:merge-source rules change from 'Use Parent Data' to 'Use Parent Status'.

## xsl:merge-action

|          |                   |
| -------- | ----------------- |
| CATEGORY |                   |
| PARENT   | xsl:merge         |
| CHILDREN |                   |
| CONTENT  |                   |
| TRACE    | No                |
| RULE     | Use Parent Status |

#### Comment

Tested as part of xsl:merge.

If xsl:merge is hit then it is safe to say that xsl:merge-action is also hit. Note: It would be possible for xsl:merge-action to Use Descendant Data, but the suggestion is that it follow the same rule as other xsl:merge-\* descendants of xsl:merge.

The sequence constructor in xsl:merge-action is traced.


## xsl:merge-source

|          |                   |
| -------- | ----------------- |
| CATEGORY |                   |
| PARENT   | xsl:merge         |
| CHILDREN | xsl:merge-key     |
| CONTENT  |                   |
| TRACE    | No                |
| RULE     | Use Parent Status |

#### Comment

Tested as part of xsl:merge.

If xsl:merge is hit then it is safe to say that xsl:merge-source is also hit.

## xsl:next-match

|              |                                             |
| --------     | ------------------------------------------- |
| CATEGORY     | Instruction                                 |
| PARENT       |                                             |
| CHILDREN     | xsl:fallback, xsl:with-param                |
| CONTENT      |                                             |
| TRACE (12.9) | Yes                                         |
| TRACE (13.0) | Yes (on descendant if sequence constructor) |
| RULE         | Use Trace, Descendant or Miss               |

## xsl:value-of

|              |                               |
| --------     | ----------------------------- |
| CATEGORY     | Instruction                   |
| PARENT       |                               |
| CHILDREN     |                               |
| CONTENT      |                               |
| TRACE (12.9) | Yes                           |
| TRACE (13.0) | On descendant                 |
| RULE         | Use Trace, Descendant or Miss |


# Changes Needed
## xsl:apply-imports
Add new test with `xsl:with-param` to `xsl-apply-import-01.xsl`.

Need to have different rules for Saxon 12 /13:
- 12.9 - traced on the element
- 13.0 - traced on the element if no sequence constructor, else traced on a descendant

For 13.0 the rule needs to be:
- `Use Trace Data` if no children
- `Use Descendant Data` if children

But if the Saxon 13.0 rule is used with Saxon 12.9 the `xsl:apply-imports` is missed if is has children.

The options could be (thinking aloud at this point without yet considering if these are feasable/sensible):
1. have different `coverage-compuite-status.xsl` stylesheets depending on the Saxon version
2. have different modes on the templates in  `coverage-compuite-status.xsl` to reflect the Saxon version
3. add the Saxon version into the match expressions

The same is true for other elements.

## xsl:fork
Trace: Yes, on descendant   
Rule change to Use Descendant Data.   

## xsl:next-match
Trace: Yes, on descendant if sequence constructor  
Rule changes from  `Use Trace Data` to 
- `Use Trace Data` if no children
- `Use Descendant Data` if children

## xsl:value-of
- 12.9
  - Trace yes
  - Rule `Use Trace Data`
- 13.0 
  - Trace: Yes (on descendant if sequence constructor)
  - Rule: Use Descendant Data if sequence constructor else Use Trace Data

