## Raw Coverage using XSpec Trace

| Element | Parent | Hit | Missed |
| ------- | ------ | --- | ------ |
| xsl:accept | xsl:use-package |    |       |
| xsl:accumulator | xsl:package |    |       |
| xsl:accumulator | xsl:stylesheet |    |       |
| xsl:accumulator | xsl:transform |    |       |
| xsl:accumulator-rule | xsl:accumulator |    |       |
| xsl:analyze-string | xsl:fallback |    |       |
| xsl:analyze-string | xsl:matching-substring |    |       |
| xsl:analyze-string | xsl:non-matching-substring |    |       |
| xsl:apply-imports |  |    |       |
| xsl:apply-templates |  |    |       |
| xsl:array |  |    |       |
| xsl:array-member |  |    |       |
| xsl:assert |  |    |       |
| xsl:attribute | xsl:attribute-set |    |       |
| xsl:attribute |  |    |       |
| xsl:attribute-set | xsl:package |    |       |
| xsl:attribute-set | xsl:stylesheet |    |       |
| xsl:attribute-set | xsl:transform |    |       |
| xsl:break |  |    |       |
| xsl:call-template |  |    |       |
| xsl:catch | xsl:try  |    |       |
| xsl:character-map | xsl:package |    |       |
| xsl:character-map | xsl:stylesheet |    |       |
| xsl:character-map | xsl:transform |    |       |
| xsl:choose |  |    |       |
| xsl:comment |  |    |       |
| xsl:context-item | xsl:template |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |
|  |  |    |       |







Following halted:

This page contains details of which nodes Saxon 13.0 does not trace. I've used the output from `-TC` to list the elements on lines that are not listed in the trace output.

xsl-choose-01
- xsl:choose
- xsl:otherwise
- xsl:when on  a single line (<xsl:when test="2 eq 2"></xsl:when>)

xsl-comment-01
xsl-context-item-01
- xsl:context-item
xsl-copy-01
xsl-copy-of-01
xsl-decimal-format-01
- xsl:decimal-format
xsl-document-01
xsl-element-01
xsl-evaluate-01
- xsl:sort
- xsl:evaluate (when a child of xsl:sort)
- xsl:value-of
- xsl:variable (in some cases)
- xsl:with-param (as a child of xsl:evaluate)
- xsl:sequence

