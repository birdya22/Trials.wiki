# Code Coverage Changes for Saxon 13.0

# Changes Needed
## xsl:apply-imports
Add new test with `xsl:with-param`.
Rule changes from  `Use Trace Data` to 
- `Use Trace Data` if no children
- `Use Descendant Data` if children

## xsl:choose
Want to understand more about when it is traced and when the trace is on a descendant.
The rule change is likely to be `Use Descendant Data`.

## xsl:fork
Trace: Yes, on descendant   
Rule change to Use Descendant Data.   
