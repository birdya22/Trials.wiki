# Summary of Code Coverage Differences

This is a short summary of the differences in code coverage between Saxon 12.9 and 13.0.
- text nodes are traced with a column number for the end of the text
- quite a new elements are no longer traced on the element itself, but on a descendant node
  - xsl:apply-imports (only if it has a sequence constructor)
  - xsl:choose (sometimes traced on the element and sometimes on descendants - need to try and work out what happens)
  - xsl:fork
  - xsl:merge
  - xsl:next-match (only if it has a sequence constructor)
- some elements are no longer traced at all
  - xsl:value-of
  - xsl:variable