# Code Coverage Changes to Support Saxon 13.0

## Summary of Code Coverage Differences
This is a short summary of the differences in code coverage between Saxon 12.9 and 13.0.
- text nodes are traced with a column number for the end of the text
- some elements are always traced on descendant nodes, not the node itself
  - xsl:fork
  - xsl:merge
- some elements are traced on the element itself, or on a descendant node
  - xsl:apply-imports (on a descendant element if it has a sequence constructor)
  - xsl:choose (sometimes traced on the element and sometimes on descendants)
  - xsl:next-match (on a descendant element if it has a sequence constructor)
  - xsl:value-of
- some instances of elements are no longer traced at all
  - xsl:variable
- some text nodes are traced with a column number of 2 (indicates the column is within a child node)

## Summary of Suggested Changes
Given that Saxon tracing is different between Saxon 12.9 and 13.0, the rules need to support both versions because XSpec doesn't want coverage with Saxon 13.0 to be good but coverage with Saxon 12.9 to get worse because of rule changes.

The suggested changes are:
- a new template rule that handles the differences between 12.9 and 13.0 e.g. where the trace can be on the element or a descendant.
- `xsl:merge-action` and `xsl:merge-source` to `Use Parent Status` rather than `Use Parent Data` because `xsl:merge` is traced on a descendant.
- a change to `XSLTCoverageTraceListener` to add a couple of classes to the `getLocation` method to provide sensible column values, rather than '2' (deals with coverage changes in `text-node-01`).
 
A couple of test changes (more than just comments):
- `xsl-apply-imports-01` - add a test where it has a sequence constructor.
- `xsl-param-02` - change `test="1"` and `test="0"` to `test="1 eq 1"` and `test="1 eq 2"` to get better tracing of the `xsl:if` statements (I need to look at the current situation in more detail).

## Consequences of Suggested Changes
I have tried the changes above and a summary of code coverage is in the attached HTML file (with a .txt on the end).
There is a description of the 4 test sets at the top and each set is compared to the first one (the baseline).
There is no affect on the code coverage when using Saxon 12.9 after the changes. 
The differences in the 3rd set, Saxon 13.0 with the changes, are:
- xsl-evaluate-01 - `xsl:sequence` is not traced
- xsl-if-01 - a text node is now traced
- xsl-map-01 - 2 xsl:variable elements go from hit to missed where their contents are unknown
- xsl-param-01 - lots of text nodes are now traced, but 2 xsl:if elements are not traced (see suggested test change above) 
- xsl-variable-01 - xsl:variable goes from hit to missed. It has no sequence constructor and isn't traced. 


## Changes to xslt-code-coverage-by-element.md

## Rules

- **Trace, Descendant or Miss** - If the trace data has a "hit" element, mark node as a 'hit', If the trace data has a "hit" element for a descendant of this node, then mark this node as a 'hit'. Otherwise, mark this node as 'missed'. This is for elements that are traced on the element or a descendant. If there is no hit then it is missed.

## Saxon Version(s) Reflected in this Document

12.9 and 13.0

## xsl:apply-imports

|              |                                             |
| ------------ | --------------                              |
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
| TRACE (13.0) | On element or descendant      |
| RULE         | Use Trace, Descendant or Miss |


## xsl:fork

|              |                                                |
| ------------ | ---------------------------------------------- |
| CATEGORY     | Instruction                                    |
| PARENT       |                                                |
| CHILDREN     | xsl:fallback, xsl:for-each-group, xsl:sequence |
| CONTENT      |                                                |
| TRACE (12.9) | Yes                                            |
| TRACE (13.0) | On descendant                                  |
| RULE         | Use Trace, Descendant or Miss                  |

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
| ------------ | ------------------------------------------- |
| CATEGORY     | Instruction                                 |
| PARENT       |                                             |
| CHILDREN     | xsl:fallback, xsl:with-param                |
| CONTENT      |                                             |
| TRACE (12.9) | Yes                                         |
| TRACE (13.0) | Yes (on descendant if sequence constructor) |
| RULE         | Use Trace, Descendant or Miss               |

## xsl:value-of

|              |                               |
| ------------ | ----------------------------- |
| CATEGORY     | Instruction                   |
| PARENT       |                               |
| CHILDREN     |                               |
| CONTENT      |                               |
| TRACE (12.9) | Yes                           |
| TRACE (13.0) | On descendant                 |
| RULE         | Use Trace, Descendant or Miss |

## xsl:variable

|          |                               |
| -------- | ----------------------------- |
| CATEGORY | Declaration/Instruction       |
| PARENT   |                               |
| CHILDREN |                               |
| CONTENT  |                               |
| TRACE    | Sometimes                     |
| RULE     | Use Trace, Descendant or Miss |

#### Comment

Note: optimization settings affect the tracing.


