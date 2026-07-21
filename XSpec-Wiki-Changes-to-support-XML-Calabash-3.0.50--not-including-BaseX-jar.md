XSpec Wiki Changes to support XML Calabash 3.0.50+ not including BaseX jar

# [Requirements > XQuery with BaseX Processor](https://github.com/xspec/xspec/wiki/Requirements#xquery-with-basex-processor)
Note: added the final bullet

## XQuery with BaseX Processor
This is supported only when launching with XML Calabash 3 and requires the XML Calabash 3 BaseX extension.
  - Download the same version of [`basex-3.y.z.zip`](https://codeberg.org/xmlcalabash/xmlcalabash3/releases) as XML Calabash 3 and unzip it
  - From the extra directory of this archive, copy the individual `*.jar` files directly into the corresponding extra subdirectory of your XML Calabash 3 installation
  - If using XML Calabash 3.0.50, or later, install [BaseX](https://basex.org/) locally (XML Calabash no longer delivers it).

# [Running with XProc > XSpec test for XQuery with XProc 3 and BaseX XQuery processor]()
Note: added text to end of sentence.  
Note: added basex.jar to both command lines. Also Linux/maCOS was missing " at the start.

To run the same test with BaseX instead of Saxon as the XQuery processor, first complete the setup with the optional basex-3.y.z.zip download, plus the BaseX install if using XML Calabash 3.0.50 or later. 

java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.34.jar;/tmp/xmlcalabash3/extra/*;/tmp/basex/basex.jar" \
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.34.jar;C:\xmlcalabash3\extra\*;c:\basex\basex.jar" ^


# Running with XProc > XSpec test for Schematron with XProc 3 and XQS implementation of Schematron
Note: added the same text as above. Also changed `SchXslt` to `SchXslt2`.   
Note: added basex.jar to both command lines.

If your Schematron schema uses an XQuery-based `queryBinding`, the schema should be processed with an XQuery-based implementation of Schematron like XQS, instead of an XSLT-based implementation of Schematron like SchXslt2. To run an XSpec test for such a schema, first complete the setup with the optional basex-3.y.z.zip download, plus the BaseX install if using XML Calabash 3.0.50 or later.

java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.34.jar:/tmp/xmlcalabash3/extra/*;/tmp/basex/basex.jar" \
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.34.jar;C:\xmlcalabash3\extra\*;c:\basex\basex.jar" ^
