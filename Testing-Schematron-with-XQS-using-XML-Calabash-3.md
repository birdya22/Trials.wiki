# Testing Schematron with XQS using XML Calabash 3

If your Schematron schema uses an XQuery-based queryBinding, the schema should be processed with an XQuery-based implementation of Schematron like XQS, instead of an XSLT-based implementation of Schematron like SchXslt2. To run an XSpec test for such a schema, first complete the setup with the optional basex-3.y.z.zip download. Then, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).
2. Run an XSpec test for Schematron with XQS as follows:

For Linux/macOS:

```
java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.34.jar:/tmp/xmlcalabash3/extra/*" \
     com.xmlcalabash.app.Main \
     --config:src/xproc3/schematron-xqs/xmlcalabash3-config.xml \
     --input:source=test/xqs/schematron-for-xqs-expect.xspec \
     --output:result=test/xqs/schematron-for-xqs-expect-result.html \
     src/xproc3/schematron-xqs/run-schematron-xqs.xpl \
     xspec-home=file:/tmp/xspec/
```

For Windows:

```
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.34.jar;C:\xmlcalabash3\extra\*" ^
     com.xmlcalabash.app.Main ^
     --config:src/xproc3/schematron-xqs/xmlcalabash3-config.xml ^
     --input:source=test/xqs/schematron-for-xqs-expect.xspec ^
     --output:result=test/xqs/schematron-for-xqs-expect-result.html ^
     src/xproc3/schematron-xqs/run-schematron-xqs.xpl ^
     xspec-home=file:///C:/xspec/
```

where:

- -cp is the classpath for XML Calabash
- com.xmlcalabash.app.Main is the entry point to XML Calabash
- --config points to a configuration file that specifies BaseX as the XQuery processor
- --input:source is the input port with the XSpec test to be executed
- --output:result is the output port where the HTML report will be stored
- run-schematron-xqs.xpl is the XProc 3 harness for Schematron via XQS
- xspec-home is the absolute URI of the XSpec installation

Output:

```batch
XSpec v3.3.1
Checking for deprecated Saxon versions: Passed
passed: 38 / pending: 0 / failed: 0 / total: 38
```

The HTML report file is created in the location specified by --output:result.
