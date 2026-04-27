...

_**NEW**_: section on XProc tests

## Running XProc tests on Ant
To run [XSpec tests for XProc](Getting-Started-with-Xspec-for-Testing-XProc) on Ant, specify `test.type=p` in addition to the test name and XML Calabash 3 location.

For example, to run the XSpec test for the XProc file available in the tutorial directory, go to the directory where build.xml is located and run:

Linux/macOS

```
ant -lib /path/to/xmlcalabash-app-3.x.y.z.jar \
    -Dxspec.xmlcalabash.classpath=/path/to/xmlcalabash-app-3.x.y.z.jar \
    -Dxspec.xml=tutorial/xproc/xproc-testing-demo.xspec \
    -Dtest.type=p
```

Windows

```
ant -lib C:\path\to\xmlcalabash-app-3.x.y.z.jar ^
    -Dxspec.xmlcalabash.classpath=C:\path\to\xmlcalabash-app-3.x.y.z.jar ^
    -Dxspec.xml=tutorial\xproc\xproc-testing-demo.xspec ^
    -Dtest.type=p
```

...

_**NOTE**_: new Ant property

| Name | Description |
| ---- | ----------- |
| xspec.xmlcalabash.classpath | (**New in v4**) Location of XML Calabash 3 installation's `xmlcalabash-app-3.0.x.jar` file. Required when running a test for XProc. |
| xspec.xmlcalabash.config | (##New in v4.0##) XML Calabash 3 configuration file used when running XSpec tests for XProc. The value must be an absolute URI of the file, using forward slashes '/'. **Note**: The configuration file cannot contain any Saxon options - specify these using the `saxon.custom.options` property. |
| xspec.schxslt2.transpiler |(**New in v4**) File path of the SchXslt2 `transpile.xsl` file when using a version of SchXslt2 not installed with XSpec. **Optional**. |
| xspec.junit.enabled | Value `true` to enable a JUnit report. **Optional**: the default value is `false`. |
| xspec.result.junit | File path of the JUnit report XML. **Optional**: the default value is [XSpec test file name without suffix]-junit.xml file in the directory specified by xspec.dir property. |


_**NOTE**_: amended Ant properties
| Name | Description |
| ---- | ----------- |
| xspec.schematron.preprocessor.step1 | ??? |
| xspec.schematron.preprocessor.step2 | ??? |
| xspec.schematron.preprocessor.step3 | ??? |

