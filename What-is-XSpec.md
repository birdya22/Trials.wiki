_**NOTE**_: Replacement for text before BDD section (I may have got a bit carried away with expanding it)

XSpec is a unit test and [behaviour-driven development](https://en.wikipedia.org/wiki/Behavior-driven_development) (BDD) framework for XSLT, XQuery, Schematron and XProc. It is based on the Spec framework of [RSpec](https://rspec.info/), which is a BDD framework for Ruby.

XSpec consists of a syntax for describing the behaviour of XSLT, XQuery, Schematron or XProc code, and a syntax for describing the expected outcome of those descriptions.

XSpec supports testing code with a number of different processors:
- XSLT with Saxon
- XQuery with Saxon or BaseX
- Schematron with SchXslt2 when the queryBinding is XSLT-based and XQS when the queryBinding is XQuery-based
- XProc with XML Calabash 
 
XSpec is Java based and can be run using Ant, XML Calabash 3 or command scripts on Windows, Linux and Mac.
