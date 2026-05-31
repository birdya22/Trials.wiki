# Saxon 13 Release

## Changes Affecting XSpec
### Documented Changes
1. Line and column numbering is now maintained for text nodes as well as element nodes. [See](https://www.saxonica.com/documentation13/index.html#!changes/sourcedocs/12-13).   
This affect XSLT code coverage.
2. -TC command line option. [See](https://www.saxonica.com/documentation13/index.html#!using-xsl/commandline). This is in response to [Saxon #6507](https://saxonica.plan.io/issues/6507).

### Undocumented Changes (found by testing)
3. Saxon 13 includes XML Resolver 6.0.23, compared to 5.3.3 in Saxon 12.9.   
This affects quite a number of internal tests.


## Changes Needed in XSpec
1. Textnode Line/Column numbers
2. TC command line option
   - impact - unknown, needs to be investigated to see if it is 'better' than the current process.
3. XML Resolver 6.0.23
   - impact - causes errors when resources are not found (Saxon 12.9 silently ignored resources not found).
   - affected tests - 
   - resolution
     -  remove the reference to the resource that isn't found. 
     -  if a test is required for a resource that isn't found create specific tests for Saxon 12.9 and 13.
   - impact - some XQuery tests have `query="http://www.functx.com"` and this now resolves to a valid website hosting a HTML web page. Saxon complains this is not a XQuery module. (I've no idea what actually happened in Saxon 12.9).
   - affected tests - 
   - resolution - change all tests that have `query="http://www.functx.com"` to something better (tbd).

