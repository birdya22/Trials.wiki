# Summary of Code Coverage Differences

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