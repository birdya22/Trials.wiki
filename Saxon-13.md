# Saxon 13 Release

The following lists the details of my investigation into the effect of using Saxon 13.0 with XSpec.
- [XSpec User View](#xspec-user-view) 
- [Saxon Documented Changes](#saxon-documented-changes)
- [Saxon Undocumented Changes (found by testing)](#saxon-undocumented-changes-found-by-testing)
- [Impact on XSpec for Saxon Documented Changes](#impact-on-xspec-of-saxon-documented-changes)
- [Impact on XSpec for Saxon Undocumented Changes](#impact-on-xspec-of-saxon-undocumented-changes)
- [Failing tests not covered previously](#other-failing-tests)
- [List of Bats failing tests, and why](#list-of-failing-bats-test-with-the-reason-at-the-end)

I've started numbered at different values to allow new entries to be added if needed. 

I am likely to update this comment, and am fine with other people doing it as well.

I've done this for Saxon-HE and so I've ignored everything that is explicitly for XPath, XQuery, XSLT V4.

## XSpec User View
This is what I think XSpec users will probably encounter if they use Saxon 13.0 with XSpec as it is currently released (v4.0).
- Warning message `SXWN9027  Evaluation will always fail: there is no context item` will occur quite frequently. 
- If the HTML report has failures that show `pseudo-array` or `pseudo-map` these will be indented as opposed to on a single line.
- If users rely on the order of map entries their tests will probably fail due to map entries being in a different order.
- Code coverage reports will be different.
**NOTE:** in a future version of XSpec which supports Saxon 13.0 the above differences may change. 

## Saxon Documented Changes
1. Line and column numbering is now maintained for text nodes as well as element nodes. [See Change History](https://www.saxonica.com/documentation13/index.html#!changes/sourcedocs/12-13). 
2. -TC command line option. [See XSLT Command Line](https://www.saxonica.com/documentation13/index.html#!using-xsl/commandline). This is in response to [Saxon #6507](https://saxonica.plan.io/issues/6507).
3. The adaptive output method now does (fairly crude) indentation of maps and arrays if the indent serialization option is set. Previously maps and arrays were output without indentation. The adaptive serialization method has changed to output maps as {...} rather than map{...}. [See Change History](https://www.saxonica.com/documentation13/index.html#!changes/serialization/12-13)
4. In Saxon 13, map order is preserved whether or not XPath 4.0 features are enabled. [See XPath Syntax, Primary Expressions, Maps](https://www.saxonica.com/documentation13/index.html#!expressions/primary/maps)

## Saxon Undocumented Changes (found by testing)
11. Saxon 13 includes XML Resolver 6.0.23, compared to 5.3.3 in Saxon 12.9 [See Jar files included in the product](https://www.saxonica.com/documentation13/index.html#!about/installationjava/jarfiles).   
12. Error XTTE0570 has a changed message.
13. A new warning message is output: `Warning at char xx in xsl:sequence/@select on line xx column xx of *-compiled.xsl:
  SXWN9027  Evaluation will always fail: there is no context item` 

## Impact on XSpec of Saxon Documented Changes
1. Text node Line/Column numbers
   - impact: this should mean text nodes have their own line/column number, giving better coverage
   - affected tests: 38 tests in `end-to-end/cases-coverage`, but some could be due to other tracing changes
   - analysis: 
     - a quick look at some tests show the some XSLT elements are no longer traced (more work is needed)
     - all failing tests need to be individually checked
     - any changes which are not text nodes having line/column numbers need more investigation
2. -TC command line option
   - impact: could be used to replace the current code coverage mechanism
   - analysis:
     - the code says it only operates on a line basis, not nodes within a line, meaning that it is not a direct replacement
     - if does list all the lines which could be hit, meaning that if a line is not included in the output it is always 'unknown'
     - needs more investigation
3. serialization adaptive indentation
   - impact: causes `*-result.xml` compare checks to fail for `pseudo-array` and `pseudo-map` because the indentation is different in the HTML report
   - affected tests: `end-to-end/cases/report.xspec` (XSLT and XQuery), `end-to-end/cases/result-type-non-matches.xspec` (XSLT, XQuery and Schematron)
   - analysis:
     - indentation is enabled in `src/common/report-sequence.xsl`, line 440 but had no effect in Saxon 12.9
     - with indentation enabled, the output is different between Saxon 12.9 and 13.0 which would mean having separate tests for each version, adding an additional 5 tests
     - BaseX also supports 'adaptive indentation' and it is different to the way Saxon 13 displays it
   - option: turn indentation off, leaving the tests as they are and not having to have 3 sets of tests (Saxon 12.9, Saxon 13.0, BaseX (for XQuery)). It does mean users won't see the benefit of indentation 
4. Ordered maps
   - impact: the output order of map entries are different between Saxon 12.9 and 13.0
   - affected tests: `end-to-end/cases/report.xspec` (XSLT and XQuery)
   - analysis:
     - for `map:keys`, Saxon 12.9 says `Returns the set of keys found in an input map, in arbitrary order.` While the order may be arbitrary it was consistent, otherwise internal XSpec 'map' tests would fail randomly
     - for the affected test, separate versions would be needed for Saxon 12.9 and Saxon 13.0 
   - option: 
     - create separate tests for the different Saxon versions or
     - does XSpec need to test the ordering of maps? if not change the affected test to only have 1 entry (it will work for both version). 

## Impact on XSpec of Saxon Undocumented Changes
11. XML Resolver 6.0.23
   - impact 1: causes errors when resources are not found (Saxon 12.9 silently ignored resources not found).
   - affected tests: `uri-utils.xspec`, `schut-to-xslt.xspec` and see list below where is says 'XML Resolver' but not 'datypic'. Note tests run with XML Calabash 3 are not affected (3.0.47 uses XML resolver 6.0.21)
   - analysis:
     - with Saxon 13.0, running XQuery with BaseX causes BaseX to use the Saxon 13.0 delivered XML Resolver version. The [BaseX documentation](https://docs.basex.org/main/Catalog_Resolver) says 'As an alternative, Norman Walsh’s enhanced [XML Resolver](https://xmlresolver.org/) is utilized if it is found in the classpath.' Because Saxon 13.0 automatically loads its XML Resolver it is used when running BaseX (I don't know what happens with Saxon 12.9). The XQuery tests run successfully with BaseX. 
     - this seems to be a change in Saxon which causes this, because running with XML Calabash 3, or Base X (for XQuery tests) doesn't cause the error
     - but, is there a need for a test where a resource is not found. The affected tests don't care that the resource wasn't found
     - there is a XSpec change related to XML Resolver, #2090.
   - option:
     - remove the reference to the resource that isn't found in `catalog\01\example.xml`.  
     - or, if a test is required for a resource that isn't found create specific tests for the different options, which include Saxon and BaseX
   - impact 2: some XQuery tests have `query="http://www.functx.com"` and this now resolves to a valid website `https://www.datypic.com/functx/` hosting a HTML web page. Saxon complains this is not a XQuery module. (I've no idea what actually happened in Saxon 12.9).
   - affected tests: see list below which include 'datypic'. Test `issue-59_use-case-2.xspec` for XQuery also fails for the same reason, but a different `query` URI
   - option: change all tests that fail to something that is actually a XQuery module.
12. Changed message for XTTE0570
   - impact: causes an error when a XSpec test expects a specific message value.
   - affected tests: `xspec-name.xspec`
   - analysis: the Saxon change is in `net/sf/saxon/expr/parser/RoleDiagnostic.java.` and adds the word 'supplied'
   - option:
     - if the test needs to confirm as much of the message as it does, then have 2 tests, for 12.9 and 13.0
     - if the test can check a smaller part of the message then do that
     - if checking the message is not really needed, remove the `x:expect`
13. Warning SXWN9027
   - impact: this causes a lot of Bats tests to fail because it add extra lines into the output, meaning that `call :verify_line  ` checks fail
   - impact: it will also be visible to users.
   - affected tests: see the list below where it says 'SXWN9027'.
   - analysis:
     - I haven't found any documentation relating to this. It would appear to affect a lot of XSpec tests
     - the code starting at line 90 of `compiler\xslt\compile\compile-expect.xsl` causes the warning to be output (there may be other locations as well)
   - option:
     - given that the warning message says that the generated code will always fail if it is run, the code needs revising to remove the warning

## Other Failing Tests
21. `xs:dateTime` appears as instance of `xs:dateTimeStamp` in the HTML Report
   - impact: HTML report contains `xs:dateTimeStamp` rather than expected `xs:dateTime`
   - affected tests: `end-to-end\cases\issue-153.xspec`
   - analysis:
     - the XSpec code doing the work is in `common/report-sequence.xsl` function `rep:atom-type-UQName` and the first `xsl:when` is true in Saxon 13.0.
      - I've tried a simple non-Xspec test trying to reproduce this and can't
      - needs more work to understand what is happening, or accept the change and have 2 tests, one for Saxon 12.9 and one for Saxon 13.0. 
22. `xs:decimal('12')` appears as `12.0` with Saxon 12.9 and `12` with Saxon 13.0
   - impact: the comparison of `*-result.xml` failed
   - affected tests: `end-to-end\cases\xslt2.xspec` which imports `xslt1.xspec`
   - analysis
      - I've tried a simple non-Xspec test trying to reproduce this and can't.
      - needs more work to understand what is happening, or accept the change and have 2 tests, one for Saxon 12.9 and one for Saxon 13.0. 
23. Test that doesn't recognize 13 as a valid Saxon version
   - impact: testing a version less than 13 fails
   - affected tests: `version-utils.xspec`
   - option: test needs updating when Saxon 13 is supported
24. XPTY0004  In {. ge 1}: cannot compare xs:untypedAtomic to xs:integer
   - impact: `catch_stylesheet.xspec` and `external_catch_stylesheet.xspec` fails with the above error
   - analysis: this may be related to `SXWN9027`
   - option: needs to be re-run when warning `SXWN9027` is fixed to see if this is still failing. If it is it needs investigating 
25. XPTY0004  An empty sequence is not allowed as the first argument of x:copy-of-namespaces()
   - impact: `generate-node-selector.xspec`, `external_schut-to-xspec-for-xqs.xspec` and `schut-to-xspec.xspec` fails with the above error
   - analysis: this may be related to `SXWN9027`
   - option: needs to be re-run when warning `SXWN9027` is fixed to see if this is still failing. If it is it needs investigating 


### List of failing Bats test, with the reason at the end.
The numbers are the 'CASE' number from the 4.0.1 release.

 12: "XSPEC_HOME" - SXWN9027   
 15: "cd to bin dir and run CLI from there using implicit XSPEC_HOME #1568" - SXWN9027   
 24: "invoking xspec without TEST_DIR set externally (Schematron)" - SXWN9027   
 27: "CLI -e with some failures (Schematron)" - SXWN9027   
 30: "CLI -e with no failures (XQuery)" - XML Resolver datypic   
 31: "CLI -e with no failures (Schematron)" - SXWN9027   
 33: "invoking xspec with -j option generates message with JUnit report location and creates report files" - SXWN9027   
 34: "invoking xspec that passes a non xs:boolean does not raise a warning #46" - SXWN9027   
 63: "invoking xspec with path containing special chars (#84 #119 #202 #716) runs and loads doc (#610) successfully and generates HTML report file (Schematron)" - SXWN9027   
 64: "invoking xspec with Schematron XSLT provided externally uses provided XSLT for Schematron compile (CLI)" - SXWN9027   
 67: "invoking xspec with TEST_DIR creates files in TEST_DIR (XSLT)" - SXWN9027   
 69: "invoking xspec with TEST_DIR creates files in TEST_DIR (XQuery)" - XML Resolver datypic   
 70: "invoking xspec with TEST_DIR creates files in TEST_DIR (Schematron)" - SXWN9027   
 75: "Ant with minimum properties (XQuery)" - XML Resolver datypic   
 79: "Ant with catalog file path (XSLT)" - SXWN9027 and XML Resolver   
 80: "Ant with catalog file path (XQuery)" - XML Resolver   
 81: "Ant with catalog file path (Schematron)" - SXWN9027 and XML Resolver   
 84: "Ant with catalog file URI (XSLT)" - SXWN9027 and XML Resolver   
 85: "Ant with catalog file URI (XQuery)" - XML resolver   
 86: "Ant with catalog file URI (Schematron)" - SXWN9027 and XML Resolver   
 93: "Ant verbose test.type (XQuery)" - XML Resolver datypic   
 96: "CLI with -catalog file path (XSLT)" - SXWN9027 and XML Resolver   
 97: "CLI with -catalog file path (XQuery)" XML Resolver   
 98: "CLI with -catalog file path (Schematron)" - SXWN9027 and XML Resolver   
101: "CLI with -catalog file URI (XSLT)" - SXWN9027 and XML Resolver   
102: "CLI with -catalog file URI (XQuery)" - XML Resolver   
103: "CLI with -catalog file URI (Schematron)" - SXWN9027 and XML Resolver   
106: "CLI with XML_CATALOG file path (XSLT)" - SXWN9027 and XML Resolver   
107: "CLI with XML_CATALOG file path (XQuery)" - XML Resolver   
108: "CLI with XML_CATALOG file path (Schematron)" - SXWN9027 and XML Resolver   
110: "CLI with XML_CATALOG file URI (XSLT)" - SXWN9027 and XML Resolver   
111: "CLI with XML_CATALOG file URI (XQuery)" - XML Resolver   
112: "CLI with XML_CATALOG file URI (Schematron)" - SXWN9027 and XML Resolver   
149: "XSLT selecting nodes without context should be error (Ant) #423" - SXWN9027   
150: "XSLT selecting nodes without context should be error (CLI) #423" - SXWN9027   
151: "XSLT selecting nodes without context should be error (CLI -c) #423" - SXWN9027   
153: "Default @xquery-version" - XML Resolver datypic   
174: "Deprecated Saxon version" - SXWN9027   
188: "Override ID generation (XQuery)" - XML Resolver datypic   

