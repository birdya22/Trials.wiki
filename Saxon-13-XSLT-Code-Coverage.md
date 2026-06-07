# Existing XSpec Issues

## 2131 https://github.com/xspec/xspec/issues/2131




# Notes on changes from Saxon 12.9 to Saxon 13.0 in the standard `-T` XSpec trace output, using the XSpec coverage tests.

## xsl:analyze-string - no change
## xsl:apply-imports - no change
## xsl:apply-templates - no change
## xsl:attribute - no change
## xsl:attribute-set - no change
## xsl:call-template - no change
## xsl:character-map - no change
## xsl:comment - no change
## xsl:choose
12.9 - traced
13.0 - not traced

### xsl:when
12.9 - not traced - Rule is Use Descendant Data
13.0 - traced  whether it is executed or not

### xsl:otherwise
12.9 - not traced - Rule is Use Descendant Data
13.0 - same as 12.9

## xsl:context-item - no change
## xsl:copy - no change
## xsl:copy-of - no change
## xsl:fork
No longer traced on the node, but traced on a descendant.

## xsl:Sequence
Not traced in xsl:evaluate

## xsl:value-of
Not traced in xsl:evaluate
Not traced in xsl:fallback (-TC doesn't include the line either)



