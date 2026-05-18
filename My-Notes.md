## Thoughts on supporting XQuery with BaseX

The current situation with external executables is as follows:
- XML Calabash 3 required for testing XProc
- XML Calabash 3 with BaseX extension required for testing XQuery with BaseX
- BaseX required for testing Schematron with XQuery-based query-binding
- BaseX required for testing with XQuery (scripts and Ant)

There are 4? cases to consider:
1. End user running tests
2. BATS tests run via script commands
3. End to End tests run via Ant
4. Other tests run via Ant

Internal tests have a PI 'xspec-test' which defines Ant properties to set when running the tests.
Note that none of the files in the tutorial directory have any of these PIs (because it would be confusing to the end user).

The configuration settings for all of these have to work together.
My current thoughts are about BaseX configuration for Schematron and XQuery in Ant.

The current situation is that run-e2e-tests.cmd sets the following:
- -Dxspec.xmlcalabash.classpath="%XMLCALABASH3_JAR%"
- -Dxspec.basex.classpath="%BASEX_JAR%"

xspec.xmlcalabash.classpath doesn't affect anything other than using XML Calabash 3.
xspec.basex.classpath is set in case it is needed for Schematron, but this causes issues for XQuery:
- it means tests don't need to worry about setting it individually

Could remove `-Dxspec.basex.classpath="%BASEX_JAR%"` from `run-e2e-tests.cmd` and
- force internal tests to define `<?xspec-test xspec.basex.classpath=%BASEX_JAR%?>` 
- plus potentially split a test into multiple versions where it will test XQuery and Schematron and yoou want 1 with and 1 without BaseX.




WIP for configuration.

| TYPE | SCRIPTS | ANT |
| ---- | ------- | --- |
| User XQuery Saxon |  | |
| User XQuery BaseX | XQUERY_PROCESSOR and BASEX_JAR | xspec.xquery.processor and xspec.basex.classpath |
| User Sch with XQS | BASEX_JAR | xspec.basex.classpath |
| XSpec XQuery BaseX | N/A | xspec.xquery.processor=basex |
| XSpec XQuery Saxon | N/A |  |
| XSpec Sch XQS | BASEX_JAR | xspec.basex.classpath |
| Bats XQuery BaseX | XQUERY_PROCESSOR and BASEX_JAR | xspec.xquery.processor and xspec.basex.classpath |
| Bats XQuery Saxon |  |  |
 



