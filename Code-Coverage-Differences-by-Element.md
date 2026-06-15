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
| xsl-with-param-01 | 97 | h to m | sequence constructor |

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
| xsl-param-02 | 149 | h to m | see test |
| xsl-param-02 | 188 | h to m | see test |

## xsl:merge
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xsl-merge-01 | 20 | h to m | |

## xsl:next-match
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xsl-next-match-01 | 27 | h to m | sequence constructor |
| xsl-with-param-01 | 197 | h to m | sequence constructor |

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
The `xsl:value-of` with a @select and no sequence constructor in `xsl-value-of-01` is traced on the node.
The `xsl:value-of` with no @select and a `xsl:fallback` child is traced on the node. Question - is this just for `xsl:fallback`?
| Test | Line |  Difference | Structure | Trace |
| ---- | ---- | ----------- | --------- | ----- |
| text-node-01.xsl | 40 | h to m | TVT with variable |
| xsl-evaluate-01 | 29 | h to m | No attributes, sequence constructor | node in 12.9, descendant in 13.0 |
| xsl-fallback-01 | ?? | h to m | No attributes, sequence constructor | node in 12.9, descendant in 13.0 |
| xsl-value-of-01 | 14 | h to m | No attributes, sequence constructor | node in 12.9, descendant in 13.0 |

## xsl:variable
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xsl-evaluate-01 | 37 | h to m | @name, sequence constructor |
| xsl-evaluate-01 | 52 | h to m | @name, sequence constructor |
| xsl-for-each-group-01 | 15 | h to m | @name, @as, sequence constructor |
| xsl-map-01 | 30 | h to m | @name, @as, sequence constructor |
| xsl-map-01 | 49 | h to m | @name, @as, sequence constructor |
| xsl-map-01 | 57 | h to m | @name, @as, sequence constructor |
| xsl-map-01 | 63 | h to m | @name, @as, sequence constructor |
| xsl-map-01 | 67 | h to m | @name, @as, sequence constructor |
| xsl-merge-01 | 9 | h to m | @name, sequence constructor |
| xsl-merge-01 | 14 | h to m | @name, sequence constructor |
| xsl-perform-sort-01 | 10 | h to m | @name, sequence constructor |
| xsl-perform-sort-01 | 21 | h to m | @name, @as, sequence constructor |
| xsl-sort-01 | 79 | h to m | @name, sequence constructor |
| xsl-variable-01 | 33 | h to m | @name, @select, sequence constructor |
| xsl-variable-01 | 34 | h to m | @name, sequence constructor |
| xsl-variable-01 | 38 | h to m | @name, @as, sequence constructor |
| xsl-with-param-01 | 45 | h to m | @name, sequence constructor |

## xsl:with-param
| Test | Line |  Difference | Structure |
| ---- | ---- | ----------- | --------- |
| xsl-next-match-01 | 28 | h to m | See test |
| xsl-with-param-01 | 98 | h to m | ??? |
| xsl-with-param-01 | 198 | h to m | ??? |

