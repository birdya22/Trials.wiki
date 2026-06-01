# Saxon 13 Release

This lists changes in Saxon which may affect XSpec.

## Changes Affecting XSpec
### Documented Changes
I've ignored everything that is explicitly for XPath, XQuery, XSLT V4.
1. Line and column numbering is now maintained for text nodes as well as element nodes. [See](https://www.saxonica.com/documentation13/index.html#!changes/sourcedocs/12-13). 
2. -TC command line option. [See](https://www.saxonica.com/documentation13/index.html#!using-xsl/commandline). This is in response to [Saxon #6507](https://saxonica.plan.io/issues/6507).
3. A new vendor option has been added to the fn:transform function. Setting the option saxon:write-result-documents to true() changes the way the output of xsl:result-document instructions is handled. Instead of being returned in the result map returned by fn:transform, they are handled by the result document handler registered with the primary transformation, or the default result document handler otherwise: this has the effect of writing the secondary results directly to filestore. [See](https://www.saxonica.com/documentation13/index.html#!changes/extensions/12-13). This does work with SaxonJ-HE 13, but is it relevant for XSpec?
4. The adaptive output method now does (fairly crude) indentation of maps and arrays if the indent serialization option is set. Previously maps and arrays were output without indentation. The adaptive serialization method has changed to output maps as {...} rather than map{...}. [See](https://www.saxonica.com/documentation13/index.html#!changes/serialization/12-13)
5. In Saxon 13, map order is preserved whether or not XPath 4.0 features are enabled. [See](https://www.saxonica.com/documentation13/index.html#!expressions/primary/maps)

### Undocumented Changes (found by testing)
21. Saxon 13 includes XML Resolver 6.0.23, compared to 5.3.3 in Saxon 12.9.   
22. Error XTTE0570 has a changed message
23. A new warning message is output: `Warning at char xx in xsl:sequence/@select on line xx column xx of *-compiled.xsl:
  SXWN9027  Evaluation will always fail: there is no context item` 
24. `xs:dateTime` appears as instance of `xs:dateTimeStamp`


## Changes Needed in XSpec
### Documented Changes
1. Text node Line/Column numbers
   - impact: should mean text nodes have their own line/column number, giving better coverage, but needs more checking
   - affected tests: around 38 tests in `end-to-end/cases-coverage`
   - resolution:
     - all failing tests need to be individually checked
     - hopefully more nodes will be 'hit' and the XSpec test can be updated accordingly
     - any changes which are not text nodes having line/column numbers need more investigation
2. TC command line option
   - impact: unknown, needs to be investigated to see if it is 'better' than the current process.
3. fn:transform change   
4. serialization adaptive indentation
   - impact: causes `*-result.xml` compare checks to fail for `pseudo-array` and `pseudo-map` because the indentation is different
   - affected tests: `end-to-end/cases/report.xspec` (XSLT and XQuery), `end-to-end/cases/result-type-non-matches.xspec` (XSLT, XQuery and Schematron).
   - resolution: need to decide if indentation is required to be set. It affects what the user sees in the HTML report. There was no indentation in 12.9, and it doesn't look that good in 13.0. (Line 440 in report-sequence.xsl).
   - other note - this may also be related to what I've seen from BaseX (need to check which tests). 
5. Ordered maps
   - impact: the output order of map entries may be different between Saxon 12.9 and 13.0.
   - impact: can a map be created that produces the same output in Saxon 12.9 and 13.0 so, or will 2 separate tests be needed.
   - affected tests: tbc
   - resolution: tbd

**Undocumented changes**

21. XML Resolver 6.0.23
   - impact 1: causes errors when resources are not found (Saxon 12.9 silently ignored resources not found).
   - affected tests: tbs
   - analysis: I'm not sure whether it is the new XML Resolver or changes in Saxon which have caused this. To try and clarify I suggest raising an issue on Saxonica to ask. 
   - analysis: is there a need for a test where a resource is not found. The test wasn't having any effect prior to Saxon 13.0.
   - analysis: there is a XSpec change related to XML Resolver, #2090.
   - resolution
     - remove the reference to the resource that isn't found in `catalog\01\example.xml`.  
     - if a test is required for a resource that isn't found create specific tests for Saxon 12.9 and 13.
   - impact 2: some XQuery tests have `query="http://www.functx.com"` and this now resolves to a valid website `https://www.datypic.com/functx/` hosting a HTML web page. Saxon complains this is not a XQuery module. (I've no idea what actually happened in Saxon 12.9).
   - affected tests: see list below which include 'datypic'.
   - resolution: change all tests that have `query="http://www.functx.com"` to something better (tbd).
22. Changed message for XTTE0570
   - impact: causes an error when a XSpec test expects a specific message value. Change is in `net/sf/saxon/expr/parser/RoleDiagnostic.java.`
   - affected tests: xspec-name.xspec
   - resolution
     - if the test needs to confirm as much of the message as it does, then have 2 tests, for 12.9 and 13.0
     - if the test can check a smaller part of the message then do that
     - if checking the message is not really needed, remove the `x:expect`
23. Warning SXWN9027
   - impact: this causes a lot of Bats tests to fail because it add extra lines into the output, meaning that `call :verify_line  ` checks fail
   - impact: it will also be visible to users.
   - affected tests: see the list below.
   - analysis: I haven't found any documentation relating to this.
   - resolution
     - it is the code starting at line 90 of `compiler\xslt\compile\compile-expect.xsl` that causes the warning to be output
     - rather than just fix the Bats tests, given that the warning message says that the generated code will always fail if it is run, the code needs revising to remove the warning.
24. `xs:dateTime` appears as instance of `xs:dateTimeStamp`
   - impact: HTML report contains `xs:dateTimeStamp` rather than expected `xs:dateTime
   - affected tests: `end-to-end\cases\issue-153.xspec`
   - analysis:
     - the XSpec code doing the work is in `common/report-sequence.xsl` function `rep:atom-type-UQName` and the first `xsl:when` is true in Saxon 13.0.
      - I've tried a simple non-Xspec test trying to reproduce this and can't.
      - Needs more work to understand what is happening, or accept the change and have 2 tests, one for Saxon 12.9 and one for Saxon 13.0. 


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

