# Testing XQuery with BaseX using XML Calabash 3

After completing the setup, do the following:

1. Navigate to your XSpec directory (not essential but simplifies the relative paths in the sample command below).
2. Run an XSpec test for XQuery as follows:

For Linux/macOS:

```
java -cp /tmp/xmlcalabash3/xmlcalabash-app-3.0.34.jar;/tmp/xmlcalabash3/extra/*" \
     com.xmlcalabash.app.Main --configuration:src/xproc3/schematron-xqs/xmlcalabash3-config.xml \
     --input:source=tutorial/xquery-tutorial.xspec \
     --output:result=tutorial/xquery-tutorial-result.html \
     src/xproc3/run-xquery.xpl \
     xspec-home=file:/tmp/xspec/
```

For Windows:

```
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.34.jar;C:\xmlcalabash3\extra\*" ^
     com.xmlcalabash.app.Main --configuration:src/xproc3/schematron-xqs/xmlcalabash3-config.xml ^
     --input:source=tutorial/xquery-tutorial.xspec ^
     --output:result=tutorial/xquery-tutorial-result.html ^
     src/xproc3/run-xquery.xpl ^
     xspec-home=file:///C:/xspec/
```

where:
- -cp is the classpath that includes the XML Calabash jar file and the basex jar files in the extras directory
- -configuration is the XML Calabash configuration file which specifies that BaseX is used as the default XQuery processor
- --input:source is the input port with the XSpec test to be executed
- --output:result is the output port where the HTML report will be stored
- run-xquery.xpl is the XProc 3 harness for XQuery
- xspec-home is the absolute URI of the XSpec installation
