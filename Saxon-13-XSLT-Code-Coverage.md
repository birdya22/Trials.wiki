# Existing XSpec Issues

## 2131 https://github.com/xspec/xspec/issues/2131
### Update coverage for xsl:on-empty, xsl:non-empty with Saxon 12.7
Update XSpec coverage status handling of xsl:on-empty and xsl:on-non-empty and the writeup in xslt-code-coverage-by-element.md?


## 2130 https://github.com/xspec/xspec/issues/2130
### Update or remove comments in coverage test XSLT files as needed to reflect Saxon 12.7


## 2129 https://github.com/xspec/xspec/issues/2124

### Update xslt-code-coverage-by-element.md as needed to reflect Saxon 12.7

## 2128 https://github.com/xspec/xspec/issues/2128

### Code coverage reporting for accumulators with Saxon 12.7

From https://github.com/xspec/xspec/issues/2112: Update XSpec to take advantage of new xsl:accumulator-rule tracing in Saxon 12.6/12.7. (Caveat: After we make that update, coverage reports generated with Saxon 12.4 will have xsl:accumulator-rule elements and descendant nodes changed from 'unknown' to 'miss'.)
Change goes from 8/0/0 to 11/7/0 where the 7 missed are all `xsl:accumulator`s that are not used. 


## 2124 https://github.com/xspec/xspec/issues/2124
### Un-traced xsl:variable State Depends on State of First Non xsl:variable Following Sibling
See issue.


# Notes on changes from Saxon 12.9 to Saxon 13.0 in the standard `-T` XSpec trace output, using the XSpec coverage tests.

## xsl:choose
`xsl-choose-01.xsl` coverage goes from 23/20/18 hit/missed/unknown to 14/29/18 between 12.9 and 13.0. There are 9 `xsl:choose` elements in `xsl-choose-01.xsl`. They are all a child of a literal element.
`xsl-variable-01.xsl` has 1 `xsl:choose` that is traced on the first child. Child of `xsl:template` following `xsl:variable`.
12.9 - traced on the node
13.0 - traced on the first child

BUT, some  `xsl:choose` are traced
`coverage_by-child-nodes.xsl` has 2. Both child of `xsl:template`.
`external_issue-2071-call-function-coverage.xsl` has 1. Child of `xsl:function`, follows `xsl:param`.
`issue-1917-choose-first.xsl` has 1. Child of `xsl:function`, follows `xsl:param`.
`issue-1917-variable-first.xsl` has 1. Child of `xsl:function`, follows `xsl:param`.
`xsl-param-02.xsl` has 2. Both child of `xsl:param`, follows literal element,

Need to understand more.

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



