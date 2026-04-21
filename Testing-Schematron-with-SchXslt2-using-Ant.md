# Testing Schematron with SchXslt2 using Ant

To run [XSpec tests for Schematron](https://github.com/xspec/xspec/wiki/Getting-Started-with-XSpec-and-Schematron) on Ant, specify test.type=s in addition to the test name and Saxon location.

For example, to run the XSpec test for the Schematron file available in the tutorial directory, go to the directory where build.xml is located and run:

## Linux/macOS

```
ant -lib /path/to/saxon.jar \
    -Dxspec.xml=tutorial/schematron/demo-02-PhaseA.xspec \
    -Dtest.type=s
```


## Windows

```
ant -lib C:\path\to\saxon.jar ^
    -Dxspec.xml=tutorial\schematron\demo-02-PhaseA.xspec ^
    -Dtest.type=s
```

Add the option -Dxspec.fail=false to complete the build even with failing tests. For other options, see the list of [Ant properties](https://github.com/xspec/xspec/wiki/Running-with-Ant#ant-properties).
