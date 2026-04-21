## General
Testing with XSpec has 3 parts, which are:
- the type of code to be tested (XSLT, XQuery, Schematron, XProc)
- the processor used to execute the test code (Saxon, BaseX, SchXslt2, XQS, XML Calabash3)
- the tool used to run the test (Command scripts, Ant, XML Calabash3) 

The allowed combinations are shown in the following table:

| Test       | Processor     | Cmd Script | Ant | XML Calabash3 |
| -----      | ----          | ---------- | --- | --------------|
| XLST       | Saxon         | Yes        | Yes | Yes           |
| XQuery     | Saxon         | Yes        | Yes | Yes           |
| XQuery     | BaseX         | No         | No  | Yes           |
| Schematron | SchXslt2      | Yes        | Yes | ???           |
| Schematron | XQS           | Yes        | Yes | Yes           |
| XProc      | XML Calabash3 | Yes        | Yes | Yes           |

## Common Requirements
### Java


### Saxon
XSpec requires the Saxon processor running on Java, unless using XML Calabash3, which includes Saxon.
XSpec uses Saxon internally so it is used for cases where Saxon is not the processor of choice.
...
 
### Ant
XSpec requires the Ant processor if testing is done with Ant.

### XML Calabash3
XSpec requires XML Calabash3 when testing XProc, but also if testing is done with XML Calabash3.

## Specific Test / Processor Requirements

### XSLT with Saxon Processor
There are no additional requirements.

### XQuery with Saxon Processor
There are no additional requirements.

### XQuery with BaseX Processor
A BaseX implementation must be installed, which depends on the testing tool used:
- if testing with Command Scripts or Ant download the standard BaseX version
- if testing with XML Calabash3 download the XML Calabash3 BaseX extension and install it into the XML Calabash3 'extras' folder 

### Schematron with SchXSlt2 Processor
There are no additional requirements as the SchXSLT2 processor is part of the XSpec package.

### Schematron with XQS Processor
The XQS processor is part of the XSpec package.
A BaseX implementation must be installed, which depends on the testing tool used:
- if testing with Command Scripts or Ant download the standard BaseX version
- if testing with XML Calabash3 download the XML Calabash3 BaseX extension and install it into the XML Calabash3 'extras' folder 

### XProc with XML Calabash3 Processor
There are no additional requirements.

## Operating Environment
XSpec requires an environment in which to run tests. The following are supported, and the basic requirements for each are listed: 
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
- [Java](https://adoptium.net/en-GB/temurin/releases) 17 and 21, using the Eclipse Temurin distributions of OpenJDK.
- [Saxon](https://www.saxonica.com/download/java.xml) 11 and 12. Only Saxon 12 is recommended, however.
- [XML Calabash 3](https://codeberg.org/xmlcalabash/xmlcalabash3) 3.0.44
- [BaseX](https://basex.org/) 12.2 for XQuery
- [SchXslt2](https://codeberg.org/SchXslt/schxslt2) 1.10.3
- [XQS](https://github.com/AndrewSales/XQS) 1.1.5
