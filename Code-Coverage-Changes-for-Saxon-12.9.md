# Code Coverage Changes for Saxon 12.9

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


