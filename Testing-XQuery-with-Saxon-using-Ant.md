# Testing XQuery with Saxon using Ant

To run [XSpec tests for XQuery](https://github.com/xspec/xspec/wiki/Getting-Started-with-XSpec-and-XQuery) on Ant, specify test.type=q in addition to the test name and Saxon location.

For example, to run the XSpec test for the XQuery file available in the tutorial directory, go to the directory where build.xml is located and run:

Linux/macOS

```
ant -lib /path/to/saxon.jar \
    -Dxspec.xml=tutorial/xquery-tutorial.xspec \
    -Dtest.type=q
```

Windows

```
ant -lib C:\path\to\saxon.jar ^
    -Dxspec.xml=tutorial\xquery-tutorial.xspec ^
    -Dtest.type=q
```
