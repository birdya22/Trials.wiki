# Testing XQuery with Saxon using XML Calabash 3

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).
2. Run an XSpec test for XQuery as follows:

For Linux/macOS:

```
java -jar /tmp/xmlcalabash3/xmlcalabash-app-3.0.34.jar \
     --input:source=tutorial/xquery-tutorial.xspec \
     --output:result=tutorial/xquery-tutorial-result.html \
     src/xproc3/run-xquery.xpl \
     xspec-home=file:/tmp/xspec/
```

For Windows:

```
java -jar C:\xmlcalabash3\xmlcalabash-app-3.0.34.jar ^
     --input:source=tutorial/xquery-tutorial.xspec ^
     --output:result=tutorial/xquery-tutorial-result.html ^
     src/xproc3/run-xquery.xpl ^
     xspec-home=file:///C:/xspec/
```

where:

- -jar is the XML Calabash jar file
- --input:source is the input port with the XSpec test to be executed
- --output:result is the output port where the HTML report will be stored
- run-xquery.xpl is the XProc 3 harness for XQuery
- xspec-home is the absolute URI of the XSpec installation

Output:

```batch
XSpec v3.3.1
Checking for deprecated Saxon versions: Passed
passed: 1 / pending: 0 / failed: 0 / total: 1
```

The HTML report file is created in the location specified by --output:result.
