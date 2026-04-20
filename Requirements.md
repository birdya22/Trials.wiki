## Operating Environment
XSpec requires a set of pre-requisites to run tests, which depend on how the tests are run: 
- Using Oxygen - ??? 
- Using XML Calabash 3 - this provides all the pre-requisites needed
- Using Ant - this requires Java and a Saxon XSLT processor, as well as Ant
- Using Command Scripts - this requires Java and a Saxon XSLT processor

XSpec supports testing XSLT, XQuery, Schematron and XProc in the following environments:
- XSLT, XQuery and Schematron - all of the above
- XProc - only with XML Calabash 3

XSpec supports testing XSLT, XQuery, Schematron and XProc with the following processors:
- XSLT with Saxon
- XQuery
  - with Saxon
  - with BaseX
- Schematron
  - with SchXslt2 (version 1.10.3 is installed with XSpec)
  - with XQS (version 1.1.5 is installed with XSpec) (this also requires BaseX to be installed)
- XProc with XML Calabash 3





## Java
...

## Saxon
...


## XSpec internal testing
XSpec is tested with:
- Java 17 and 21, using the Eclipse Temurin distributions of OpenJDK.
- Saxon 11 and 12. Only Saxon 12 is recommended, however.
- XML Calabash 3 3.0.44
- BaseX 12.2 for XQuery
- SchXslt2 1.10.3
- XQS 1.1.5
