...

_**NEW**_: section on XProc tests

### Running XProc tests on Ant
To run [XSpec tests for XProc](Getting-Started-with-Xspec-for-Testing-XProc) on Ant, specify `test.type=p` in addition to the test name and location of the XML Calabash 3 jar file (rather than the Saxon jar file used for other tests).

For example, to run the XSpec test for the XProc file available in the tutorial directory, go to the directory where build.xml is located and run:

**Linux/macOS**

```shell
ant -lib /tmp/xmlcalabash/xmlcalabash-app-3.0.45.jar \
    -Dxspec.xmlcalabash.classpath=/tmp/xmlcalabash/xmlcalabash-app-3.0.45.jar \
    -Dxspec.xml=tutorial/xproc/xproc-testing-demo.xspec \
    -Dtest.type=p
```

**Windows**

```winbatch
ant -lib C:\xmlcalabash\xmlcalabash-app-3.0.45.jar ^
    -Dxspec.xmlcalabash.classpath=C:\xmlcalabash\xmlcalabash-app-3.0.45.jar ^
    -Dxspec.xml=tutorial/xproc/xproc-testing-demo.xspec ^
    -Dtest.type=p
```

Note that this specific build fails because one test doesn't pass. As in the examples given for the XSpec tests for XSLT, add the option `-Dxspec.fail=false` to complete the build even with failing tests. For other options, see the list of [Ant properties](#ant-properties).


_**NOTE**_: new Ant properties. I have added the JUnit ones as well/

| Name | Description |
| ---- | ----------- |
| `xspec.xmlcalabash.classpath` | (**New in v4.0**) Location of XML Calabash 3 installation's `xmlcalabash-app-3.x.y.jar` file. Required when running a test for XProc. |
| `xspec.xmlcalabash.config` | (**New in v4.0**) XML Calabash 3 configuration file used when running XSpec tests for XProc. The value must be an absolute URI of the file, using forward slashes '/', e.g. `file:///C:/xmlcalabash/xmlcalabash3.xml`. **Note**: The configuration file cannot contain any Saxon options - specify these using the `saxon.custom.options` property. |
| `xspec.schxslt2.transpiler`[¹](#Footnotes) |(**New in v4.0**) File path of the SchXslt2 `transpile.xsl` file when using a version of SchXslt2 not installed with XSpec. **Optional**. |
| `xspec.junit.enabled` | Value `true` to enable a JUnit report. **Optional**: the default value is `false`. |
| `xspec.result.junit` | File path of the JUnit report XML. **Optional**: the default value is `[XSpec test file name without suffix]-junit.xml` file in the directory specified by `xspec.dir` property. |


_**NOTE**_: amended Ant properties - what do they need to say now XSpec supports XchXslt2

| Name | Description |
| ---- | ----------- |
| `xspec.schematron.preprocessor.step1`[¹](#Footnotes) | **(Deprecated as of v4.0)** File path of an XSLT for the 1st step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `xspec.schematron.preprocessor.step2`[¹](#Footnotes) | **(Deprecated as of v4.0)** File path of an XSLT for the 2nd step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `xspec.schematron.preprocessor.step3`[¹](#Footnotes) | **(Deprecated as of v4.0)** File path of an XSLT for the 3rd step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |

### Footnotes
1. `SCHXSLT2_TRANSPILER` cannot be used when `SCHEMATRON_XSLT_*` are set, and vice versa.
