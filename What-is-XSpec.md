XSpec is a unit test and [behaviour-driven development](https://en.wikipedia.org/wiki/Behavior-driven_development) (BDD) framework for XSLT, XQuery, Schematron and XProc. It is based on the Spec framework of [RSpec](https://rspec.info/), which is a BDD framework for Ruby.

XSpec consists of a syntax for describing the behaviour of XSLT, XQuery, Schematron or XProc code, and a syntax for describing the expected outcome of those descriptions.

XSpec supports a number of processors for testing code:
- XSLT uses Saxon
- XQuery can use Saxon or BaseX
- Schematron can use SchXslt2 when the queryBinding is 'XSLT' and XQS when the queryBinding is 'XQuery'
- XProc uses XML Calabash3 
 
XSpec is Java based and can be launched using Ant, XML Calabash3 or command scripts on Windows, Linux and Mac.

## What is BDD?
...