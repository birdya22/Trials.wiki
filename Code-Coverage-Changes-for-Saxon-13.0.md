# Code Coverage Changes for Saxon 13.0

Given that tracing is different between Saxon 12.9 and 13.0 there needs to be separate rules for some elements based on the Saxon version. This will allow more elements to be hit for 12.9 and 13.0, otherwise one of 12.9 or 13.0 will not have as many hits as it could do.

There is also the case with Saxon 13.0 that trace can be on the element or a descendant and sometimes the reason isn't clear. e.g.
- xsl:value-of with no attributes and a `xsl:fallback` child is traced on the element, but most other children put the trace on a descendant  
- xsl:choose also seems to be an example, but needs more investigation

An option would be to see if there is trace on the element first, and if not try descendants (need to check what elements this is suitable for, but would mean that the same rule could be used for 12.9 and 13.0)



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

