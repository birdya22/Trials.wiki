# Testing XSLT with Saxon using XML Calabash 3

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).
2. Run an XSpec test for XSLT as follows:


For Linux/macOS:
```
java -jar /tmp/xmlcalabash3/xmlcalabash-app-3.0.34.jar \
     --input:source=tutorial/escape-for-regex.xspec \
     --output:result=tutorial/escape-for-regex-result.html \
     src/xproc3/run-xslt.xpl \
     xspec-home=file:/tmp/xspec/
```

For Windows:
```
java -jar C:\xmlcalabash3\xmlcalabash-app-3.0.34.jar ^
     --input:source=tutorial/escape-for-regex.xspec ^
     --output:result=tutorial/escape-for-regex-result.html ^
     src/xproc3/run-xslt.xpl ^
     xspec-home=file:///C:/xspec/
```

where:
- -jar is the XML Calabash jar file
- --input:source is the input port with the XSpec test to be executed
- --output:result is the output port where the HTML report will be stored
- run-xslt.xpl is the XProc 3 harness for XSLT
- xspec-home is the absolute URI of the XSpec installation

Output:


```yaml
XSpec v3.3.1
Checking for deprecated Saxon versions: Passed
Testing with SAXON HE 12.9
No escaping
Must not be escaped at all
Test simple patterns
..When encountering parentheses
escape them.
..When encountering a whitespace character class
escape the backslash
result should have one more character than source
When processing a list of phrases
All phrase elements should remain
Strings should be escaped and status attributes should be added
      FAILED
passed: 5 / pending: 0 / failed: 1 / total: 6
```


The HTML report file is created in the location specified by --output:result.

