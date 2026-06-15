# Differences After Suggested Changes

## xsl-evaluate-01 
In 13.0 `xsl:sequence` is not traced.

## xsl-if-01
The text() node on line 18 is now traced.

## xsl-map-01
`xsl:variable` goes from hit to missed (2 times)
In both cases the contents are unknown.

## xsl-param-02
A lot of the text() nodes are now hit.
`xsl:if` on lines 149 and 188 are now missed, rather than hit. This is related to how Saxon traces `true/false, on/off, yes/no, and 1/0` in the `@test` attribute.
To clarify the test I would like to replace '1' and '0' by '1 eq 1' and '1 eq 2' which will be traced in both versions.

## xsl-variable-01
`xsl:variable` on line 33 goes from hit to missed (1 time). It is not traced and has no sequence constructor.



