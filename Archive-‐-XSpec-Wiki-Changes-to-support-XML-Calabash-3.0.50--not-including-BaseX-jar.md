XSpec Wiki Changes to support XML Calabash 3.0.50+ not including BaseX jar

# [Requirements > XQuery with BaseX Processor](https://github.com/xspec/xspec/wiki/Requirements#xquery-with-basex-processor)
Note: added the final bullet

## XQuery with BaseX Processor
This is supported only when launching with XML Calabash 3 and requires the XML Calabash 3 BaseX extension.
  - Download the same version of [`basex-3.y.z.zip`](https://codeberg.org/xmlcalabash/xmlcalabash3/releases) as XML Calabash 3 and unzip it
  - From the extra directory of this archive, copy the individual `*.jar` files directly into the corresponding extra subdirectory of your XML Calabash 3 installation
  - If using XML Calabash 3.0.50, or later, install [BaseX](https://basex.org/) locally (XML Calabash no longer delivers it from 3.0.50).

# [Requirements > Schematron with XQS Processor](https://github.com/xspec/xspec/wiki/Requirements#schematron-with-xqs-processor)
Note: Move the `Install BaseX locally` bullet into the text at the start (I'm not bothering about the XML Calabash version here just to keep it simpler)

The XQS processor is part of the XSpec package.

Running the test requires [BaseX](https://basex.org/), which needs to be installed locally. Other details depend on how you run the XSpec test:

- _(XSpec v3.3 or later)_ XProc 3
  - Requires the XML Calabash 3 BaseX extension.
  - Follow the instructions in [XQuery with BaseX Processor above](Requirements#XQuery-with-BaseX-Processor) to install it.
- _(XSpec v3.4 or later)_ `xspec.bat` or `xspec.sh` script
  - Set the `BASEX_JAR` environment variable to the path to your installed `BaseX.jar` file before you run the script.
- _(XSpec v3.4 or later)_ Ant or the Run XSpec Test Oxygen transformation scenario
  - Set the `xspec.basex.classpath` Ant property to the path to your installed `BaseX.jar`.

# [Running with XProc > Setup](https://github.com/xspec/xspec/wiki/Running-with-XProc#setup)
Note: added details about installing BaseX


2. _(Optional)_ If you want to run an XSpec test for XQuery using BaseX as the XQuery processor, or if you want to run an XSpec test for Schematron with XQS as the Schematron implementation, then also:
  - download `basex-3.y.z.zip` and unzip it. From the `extra` directory of this archive, copy the individual `*.jar` files directly into the corresponding `extra` subdirectory of your installation from step 1.
  - install [BaseX](https://basex.org/) locally e.g. `/tmp/basex/basex.jar` or `C:\basex\basex.jar`



# [Running with XProc > XSpec test for XQuery with XProc 3 and BaseX XQuery processor]()
Note: added text to end of sentence.  
Note: added basex.jar to both command lines. Also Linux/maCOS was missing " at the start.

To run the same test with BaseX instead of Saxon as the XQuery processor, first complete the setup with the optional basex-3.y.z.zip download, plus the BaseX install if using XML Calabash 3.0.50 or later. 

java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar:/tmp/xmlcalabash3/extra/*:/tmp/basex/basex.jar" \\   
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar;C:\xmlcalabash3\extra\*;C:\basex\basex.jar" ^


# [Running with XProc > XSpec test for Schematron with XProc 3 and XQS implementation of Schematron](https://github.com/xspec/xspec/wiki/Running-with-XProc#xspec-test-for-schematron-with-xproc-3-and-xqs-implementation-of-schematron)
Note: added the same text as above. Also changed `SchXslt` to `SchXslt2`.   
Note: added basex.jar to both command lines.

If your Schematron schema uses an XQuery-based `queryBinding`, the schema should be processed with an XQuery-based implementation of Schematron like XQS, instead of an XSLT-based implementation of Schematron like SchXslt2. To run an XSpec test for such a schema, first complete the setup with the optional basex-3.y.z.zip download, plus the BaseX install if using XML Calabash 3.0.50 or later.

java -cp "/tmp/xmlcalabash3/xmlcalabash-app-3.0.51.jar:/tmp/xmlcalabash3/extra/*:/tmp/basex/basex.jar" \\   
java -cp "C:\xmlcalabash3\xmlcalabash-app-3.0.51.jar;C:\xmlcalabash3\extra\*;C:\basex\basex.jar" ^


# Additional changes for Saxon 13
## [Requirements](https://github.com/xspec/xspec/wiki/Requirements)
Change 11 and 12 for 12 and 13. Leave 12 as the recommended version?

# Additional changes - other
## [Running with XProc](https://github.com/xspec/xspec/wiki/Running-with-XProc)
Remove mention of Java 11

 