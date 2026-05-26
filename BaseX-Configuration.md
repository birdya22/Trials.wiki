# My notes on running with BaseX

| No. | TYPE | VALUE | DESCRIPTION |
| --- | ---- | ----- | ----------- |
| 1   | CLI  | XQUERY_PROCESSOR | Environment variable, only valid value is `basex` to run XQuery tests with BaseX (equivalent to 2 and 3) |
| 2   | CLI  | -xquery | Command line option, only valid value is `basex` to run XQuery tests with BaseX (equivalent to 1 and 3) |
| 3   | Ant  | xspec.xquery.processor | Property, only valid value is `basex` to run XQuery tests with BaseX (equivalent to 1 and 2)  |

## Commands
### Run XQuery test with BaseX using CLI and an environment variable
CLI (Windows)
```
SET BASEX_JAR=C:\path\to\BaseX.jar
SET XQUERY_PROCESSOR=basex
xspec.bat -q xxx.xspec
```

### Run XQuery test with BaseX using CLI and a command option
CLI (Windows)
```
SET BASEX_JAR=C:\path\to\BaseX.jar
xspec.bat -q -processor basex xxx.xspec
```

### Run XQuery test with BaseX with Ant
Ant
```
-Dxspec.basex.classpath=C:\path\to\BaseX.jar
-Dxspec.xquery.processor=basex
```

## Run internal XSpec tools
*8End-to-End** to generate expected result using BaseX with XQuery
```
test\end-to-end\generate-expected.cmd -Dxspec.xquery.processor=basex
```

**End-to-End** to run tests using BaseX with XQuery
```
test\end-to-end\run-e2e-tests.cmd -Dxspec.xquery.processor=basex
```
NOTE: end-to-end coverage tests only work with XSLT so BaseX is not relevant

**XSpec Tests**
```
test\run-xspec-tests-ant.cmd -Dxspec.xquery.processor=basex
```

Bats Tests
```
SET XQUERY_PROCESSOR=basex
test\run-bats.cmd --filter="XQuery"
```

# NEED TO WORK OUT HOW TO RUN Ant Bats TESTS WITH BASEX



