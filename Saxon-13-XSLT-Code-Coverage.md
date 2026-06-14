# Existing XSpec Issues

## 2131 https://github.com/xspec/xspec/issues/2131
### Update coverage for xsl:on-empty, xsl:non-empty with Saxon 12.7
Update XSpec coverage status handling of xsl:on-empty and xsl:on-non-empty and the writeup in xslt-code-coverage-by-element.md?

Saxon 12.9 does not trace the `xsl:on-empty` or `xsl:on-non-empty` elements.
Descendants are traced and expressions in a `@select` attribute may also be traced.
Change rule to be 'Use Trace Data if select attribute. Otherwise, Use Descendant Data.'
Updates for  `xslt-code-coverage-by-element.md`, `coverage-compute-status.xsl` and `xsl-on-non-empty-01.xsl`.
`xsl-on-empty-01.xsl` comments don't need updating (they were wrong before this change, but are correct with this change).
There are updated 'expected' files in the zip. 



## 2130 https://github.com/xspec/xspec/issues/2130
### Update or remove comments in coverage test XSLT files as needed to reflect Saxon 12.7

Generally added comments in the following:
`coverage_by-child-nodes.xsl` - also removed some whitespace
`coverage-statistics.xsl`
`external_xsl-package-01.xsl` done as part of ???
`external_xsl-override-01.xsl`
`external_xsl-global-context-item-01.xsl`
`external_xsl-accept-01.xsl`
`xsl-analyze-string-01.xsl`

I didn't look at the 'issue' files.

## 2129 https://github.com/xspec/xspec/issues/2124

### Update xslt-code-coverage-by-element.md as needed to reflect Saxon 12.7

## 2128 https://github.com/xspec/xspec/issues/2128

### Code coverage reporting for accumulators with Saxon 12.7

From https://github.com/xspec/xspec/issues/2112: Update XSpec to take advantage of new xsl:accumulator-rule tracing in Saxon 12.6/12.7. (Caveat: After we make that update, coverage reports generated with Saxon 12.4 will have xsl:accumulator-rule elements and descendant nodes changed from 'unknown' to 'miss'.)

Saxon 12.9 traces the `xsl:accumulator-rule` elements, but doesn't trace the `xsl:accumulator` elements.
For `xsl:accumulator` change rule to be 'Use Descendant Data.'
For `xsl:accumulator-rule` change rule to be Use Trace Data.
The change makes the coverage go from hit/missed/unknown 8/0/0 to 11/7/0 where the 7 missed are all `xsl:accumulator` constructs that are not used. 

Updates are included for `xslt-code-coverage-by-element.md`, `coverage-compute-status.xsl` and `xsl-accumulator-01.xsl`.
There are updated 'expected' files in the zip. 

**NOTE:** The `xslt-code-coverage-by-element.md`, `coverage-compute-status.xsl` files include the changes for #2131 so #2131 must be done first.




## 2124 https://github.com/xspec/xspec/issues/2124
### Un-traced xsl:variable State Depends on State of First Non xsl:variable Following Sibling
See issue.


I've had another look at this for Saxon 12.9 and there are some changes. 
Also, I would like this to just be about code coverage using the standard optimization settings, and come back to optimization changes another time (even though there was quite a lot of effort involved).

Removing the template that matches `xsl:variable` in `coverage-compute-status.xsl` produces the following changes:
- external_xsl-package-01 - lines 119-129, 3 elements are no longer traced, all with `@select` and used.   
- xsl-evaluate-01 - line 36, 1 element with `@select` no longer traced although it is used.   
- xsl-variable-01 lines 41, 42, 44, 46/49, 51/53, 55, 57 go from hit to missed, 7 elements are no longer traced. 5 are unused and 2 are used, 1 with `@select' and 1 with no `@select` and no sequence constructor.   
- xsl-with-param-01 - line 44, 1 element with `@select` no longer traced although it is used.   

xsl-for-each-group-01, xsl-map-01, xsl-perform-sort-01 and xsl-sort-01 are not affected now.

I've updated the comments on the stylesheets.
Where the `xsl:variable` is not traced but actually used I have added ' - actually used' to the comment for some clarity.
In `xsl:variable-01.xsl` I made 1 very small change on line 51: 'variableLocalasUnused01' now has a capital 'As'.
I have deleted the `xsl:choose` element starting on line 59 as the comments suggest this was about testing of following siblings, and the code in `coverage-compute-status.xsl` that dealt with that has been deleted.  


Updates are included for xslt-code-coverage-by-element.md, coverage-compute-status.xsl, external_xsl-package-01.xsl, xsl-evaluate-01.xsl, xsl-variable-01.xsl and xsl-with-param-01.xsl.
There are updated 'expected' files in the zip.




# Notes on changes from Saxon 12.9 to Saxon 13.0 in the standard `-T` XSpec trace output, using the XSpec coverage tests.
This section just lists the differences in the coverage tests.

## text() nodes
`text-node-01.xsl` coverage goes from 34/0/0 hit/missed/unknown to 28/6/0.
The missed elements are:
- `xsl:text` with TVT containing variable (line 34)
- `xsl:sequence` with TVT containing variable (line 37)
- `xsl:value-of` with TVT containing variable (line 40)
In 13.0 the column numbers of the trace are all '2', but they were sensible in 12.9.

Possibly fix by amending `getLocation` in `XSLTCoverageTraceListener`.


## xsl:choose
23/20/18 to 14/29/18.   
- There are 9 `xsl:choose` elements in `xsl-choose-01.xsl`. They are all a child of a literal element.   
- `xsl-variable-01.xsl` has 1 `xsl:choose` that is traced on the first child. Child of `xsl:template` following `xsl:variable`.   
- 12.9 - traced on the node   
13.0 - traced on descendant   


# xsl:evaluate
39/2/0 to 36/5/1.    
- 'xsl:value-of` line 29 goes from hit to missed (not traced in 13.0, was text in 12.9).  Sequence constructor and no attributes.     
- `xsl:variable` line 37 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.    
- `xsl:sequence` line 42 goes from hit to unknown (not traced in 13.0, was Literal in 12.9). @select and no sequence constructor.     
- `xsl:variable` line 52 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.    

## xsl:fallback
19/7/8 to 18/8/8   
- 'xsl:value-of` goes from hit to missed (not traced in 13.0, was text in 12.9). Sequence constructor and no attributes. 

## xsl:for-each-group
9/0/1 to 8/1/1
- `xsl:variable` on line 15 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 

## xsl:fork
9/0/0 to 8/1/0   
- `xsl:fork` goes from hit to missed. Is traced on grandchild (child is untraced `xsl:sequence`).   

## xsl:if
9/2/2 to 10/2/1   
- text() line 18 node goes from unknown to hit (is now traced).    

## xsl:map
51/0/16 to 46/5/16
- `xsl:variable` on line 30 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 49 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 57 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 63 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 
- `xsl:variable` on line 67 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as. 

## xsl:merge
25/9/1 to 17/18/0   
- `xsl:variable` on line 9 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:variable` on line 14 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:merge` on line 20 goes from hit to missed (traced on a descendant in 13.0, on the node in 12.9).    
This make nearly all the descendants go from hit to missed.   

## xsl:next-match
19/0/0 to 17/2/0   
- `xsl:next-match` on line 27 goes from hit to missed (traced on a descendant in 13.0, on the node in 12.9). Has sequence constructor.  
- `xsl:with-param` on line 28 goes from hit to missed. text() node was traced in 12.9 but with `xsl:param` column number so `xsl:param` was hit. In 13.0 the text() node column number is at the end of the text, so `xsl:param` appears not to be hit.   

`xsl:next-match` on line 26 with no sequence constructor is traced in 13.0.

## xsl:param (02)
200/29/40 to 216/31/22   
- 18 text nodes are hit in 13.0 going from unknown to hit.
- `xsl:if` line 149 goes from hit to missed - needs more investigation
- `xsl:if` line 188 goes from hit to missed - needs more investigation
 
## xsl:perform-sort
12/0/2 to 10/2/2
- `xsl:variable` on line 10 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:variable` on line 21 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as.   

## xsl:sort
43/21/19 to 42/22/19
- `xsl:variable` on line 79 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
 
## xsl:value-of
8/0/0 to 7/1/0   
- `xsl:value-of` on line 14 goes from hit to missed (not traced in 13.0, was textin 12.9). No attributes and sequence constructor.   

## xsl:variable
42/24/0 to 39/27/0   
- `xsl:variable` on line 33 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  No Sequence constructor with @name and @select.   
- `xsl:variable` on line 34 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:variable` on line 38 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name and @as.   

## xsl:with-param
56/16/0 to 51/21/0   
- `xsl:variable` on line 45 goes from hit to missed (not traced in 13.0, was LetExpression in 12.9).  Sequence constructor with @name.   
- `xsl:apply-imports` on line 97 goes from hit to missed. No longer traced on the node, but traced on a descendant. Sequence constructor. 
Its `xsl:with-param` also goes from hit to missed.   
- `xsl:next-match` on line 197 goes from hit to missed. No longer traced on the node, but traced on a descendant. Sequence constructor.   
Its `xsl:with-param` also goes from hit to missed.   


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
 