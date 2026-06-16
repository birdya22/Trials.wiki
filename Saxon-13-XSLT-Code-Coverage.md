# Saxon 13 XSLT Code Coverage Changes


## XSLTCoverageTraceListener.java
Code coverage test `text-node-01` had 3 misses with Saxon 13.0 and in each case the column number in the trace was '2'. The class for each of these is `net.sf.saxon.expr.instruct.ValueOf`.
From previous experience the column number is the number within the body of an element rather than a number within the line. Saxonica fixed this issue previously by introducing the `getLocation` method in the XSLTtraceListener.
Some trace in `XSLTCoverageTraceListener.java` showed the following classes are containers when running the cases coverage test set:
- net.sf.saxon.style.LiteralResultElement
- net.sf.saxon.style.XSLSequence
- net.sf.saxon.style.XSLText
- net.sf.saxon.style.XSLValueOf

These have all been added to the `XSLTCoverageTraceListener.java`.




