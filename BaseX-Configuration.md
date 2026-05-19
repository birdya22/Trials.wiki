_**NOTE**_ List of configuration changes and what it means for running XSpec

| No. | TYPE | VALUE | DESCRIPTION |
| --- | ---- | ----- | ----------- |
| 1   | CLI  | XQUERY_PROCESSOR | Environment variable, only valid value is `basex` to run XQuery tests with BaseX (equivalent to 2 and 3) |
| 2   | CLI  | -xquery | Command line option, only valid value is `basex` to run XQuery tests with BaseX (equivalent to 1 and 3) |
| 3   | Ant  | xspec.xquery.processor | Property, only valid value is `basex` to run XQuery tests with BaseX (equivalent to 1 and 2)  |

## Commands
## Run single XQuery test with BaseX
CLI (Windows)
```
SET XQUERY_PROCESSOR=basex
xspec.bat -q xxx.xspec
```

CLI (Windows)
```
xspec.bat -q -xquery basex xxx.xspec
```

Ant
```
-Dxspec.xquery.processor=basex
```

## Run internal XSpec tools
End-to-End generate expected result using BaseX with XQuery
```
test\end-to-end\generate-expected.cmd -Dxspec.xquery.processor=basex
```

End-to-End run tests using BaseX with XQuery
```
test\end-to-end\run-e2e-tests.cmd -Dxspec.xquery.processor=basex
```
NOTE: end-to-end coverage tests only work with XSLT so BaseX is not relevant

XSpec Tests
```
test\run-xspec-tests-ant.cmd -Dxspec.xquery.processor=basex
```

Bats Tests
```
SET XQUERY_PROCESSOR=basex
test\run-bats.cmd --filter="XQuery"
```

# NEED TO WORK OUT HOW TO RUN Ant Bats TESTS WITH BASEX



