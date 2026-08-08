
__**NOTE**__: Add additional items to the menu and create a new `Running XSLT tests on Ant` heading

## Contents

- [Introduction](#introduction)
- [Running XSpec tests from your Ant build file](#running-xspec-tests-from-your-ant-build-file)
- [Running XSpec's Ant build file from the command line](#running-xspecs-ant-build-file-from-the-command-line)
  - [Running XSLT tests on Ant](Running-XSLT-tests-on-Ant)
  - [Running Schematron tests on Ant](Running-Schematron-tests-on-Ant)
  - [Running XQuery tests on Ant](Running-XQuery-tests-on-Ant)
  - [Running XProc tests on Ant](Running-XProc-tests-on-Ant)
- [Using Ant to run multiple XSpec tests](#using-ant-to-run-multiple-xspec-tests)
- [Ant Properties](#ant-properties)

## Running XSpec's Ant build file from the command line

You can run a single XSpec test file using Ant on the command line from the installed XSpec directory. Specify the XSpec test filename and the location of the Saxon processor.

### Running XSLT tests on Ant
For example, to run the XSpec test for the XSLT file available in the tutorial directory, go to the directory where `build.xml` is located and run:

...

__**NOTE**__: Add example of using BaseX

## Running XQuery tests on Ant

To run the same test with BaseX, specify the location of the BaseX jar file and BaseX as the processor:

**Linux/macOS**

```shell
ant -lib /path/to/saxon.jar \
    -Dxspec.xml=tutorial/xquery-tutorial.xspec \
    -Dtest.type=q ^
    -Dxspec.basex.classpath=/path/to/BaseX.jar ^
    -Dxspec.xquery.processor=basex
```

**Windows**

```winbatch
ant -lib C:\path\to\saxon.jar ^
    -Dxspec.xml=tutorial\xquery-tutorial.xspec ^
    -Dtest.type=q ^
    -Dxspec.basex.classpath=C:\path\to\BaseX.jar ^
    -Dxspec.xquery.processor=basex
```



__**NOTE**__: Add new properties

## Ant Properties

| Name | Description |
| ---- | ----------- |
| `xspec.xquery.processor` | Name of the XQuery processor, valid values are `saxon` and `basex`. The values do not have to be in lower case e.g. `Saxon`, `BaseX`. **Optional**: the default value is `saxon`. |
| `basex.custom.options` | Command-line arguments passed to BaseX. This property takes effect only when running the test. It has no effect when compiling the test or formatting the test result. **Optional**. |
