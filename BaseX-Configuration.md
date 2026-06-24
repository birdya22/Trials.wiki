# My notes on running with BaseX

## New configuration Values
| No. | TYPE | VALUE | DESCRIPTION |
| --- | ---- | ----- | ----------- |
| 1   | CLI  | XQUERY_PROCESSOR | Environment variable, only valid value is `basex`. Only relevant for CLI tests. |
| 2   | CLI  | -processor | Command line option, only valid value is `basex`.  |
| 3   | Ant  | xspec.xquery.processor | Property, only values `basex` and `saxon` do anything. Unset value, or unknown value, defaults to 'saxon' |
| 4   | XSpec | xquery-requires-saxon | `xspec-test` PI value used for those tests that will only run with Saxon |
| 5   | Xspec | xquery-requires-basex | `xspec-test` PI value used for those tests that will only run with BaseX |
| 6   | CLI   | BASEX_CUSTOM_OPTIONS | Environment variable, allows command line options to be provided to BaseX |

## Configuration
### CLI
The order is:
- `-processor` value takes precedence and can be 'saxon' or 'basex' in any case
- `XQUERY_PROCESSOR` is used if `-processor` is not set and can be 'saxon' or 'basex' in any case
- finally, the default, as per the current version, is Saxon

### Ant
The order is:
- `XQUERY_PROCESSOR` has to be set and can be 'saxon' or 'basex' in any case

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
**End-to-End** to generate expected result using BaseX with XQuery

The tests which are only run with BaseX should to be in their own directory for simplicity, otherwise all XQuery tests in the `cases` directory will be run with BaseX.
```
test\end-to-end\generate-expected.cmd -Dcases.dir=basex-cases -Dxspec.xquery.processor=basex
```

**End-to-End** to run tests using BaseX with XQuery

Note: `-Dxspec.basex.classpath="%BASEX_JAR%"` is set in `run-e2e-tests.cmd/sh`.
```
test\end-to-end\run-e2e-tests.cmd -Dxspec.xquery.processor=basex
```
NOTE: end-to-end coverage tests only work with XSLT so BaseX is not relevant

**XSpec Tests**

Note: `-Dxspec.basex.classpath="%BASEX_JAR%"` is set in `run-e2e-tests.cmd/sh`.
```
test\run-xspec-tests-ant.cmd -Dxspec.xquery.processor=basex
```

**Bats Tests**

Note: there is no current way of only running XQuery tests.
```
SET ANT_OPTIONS="-Dxspec.xquery.processor=basex"
SET XQUERY_PROCESSOR=basex
test\run-bats.cmd
```




