# Code Coverage Changes for Saxon 13.0

# Changes Needed
## xsl:apply-imports
Add new test with `xsl:with-param` to `xsl-apply-import-01.xsl`.
Trace: Yes, on descendant if sequence constructor  
Rule changes from  `Use Trace Data` to 
- `Use Trace Data` if no children
- `Use Descendant Data` if children

## xsl:fork
Trace: Yes, on descendant   
Rule change to Use Descendant Data.   

## xsl:next-match
Trace: Yes, on descendant if sequence constructor  
Rule changes from  `Use Trace Data` to 
- `Use Trace Data` if no children
- `Use Descendant Data` if children

