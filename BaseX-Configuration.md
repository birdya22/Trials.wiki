# My notes on running with BaseX

## New configuration Values
| No. | TYPE | VALUE | DESCRIPTION |
| --- | ---- | ----- | ----------- |
| 1   | CLI  | XQUERY_PROCESSOR | Environment variable, valid values are `saxon` and `basex`. The values do not have to be in lower case e.g. `Saxon`, `BaseX`. Only relevant for CLI tests when test type is XQuery (ignored for other test types). |
| 2   | CLI  | -processor | Command line option, valid values are `saxon` and `basex`. The values do not have to be in lower case e.g. `Saxon`, `BaseX`.  |
| 3   | XProc | processor | XProc option for XML Calabash only, valid values are `saxon` and `basex`. If not specified the `default-xquery-processor` configuration value is used, otherwise `saxon`. |
| 4   | Ant  | xspec.xquery.processor | Property, valid values are `saxon` and `basex`. The values do not have to be in lower case e.g. `Saxon`, `BaseX`. Defaults to 'saxon' if not set |
| 5   | CLI   | BASEX_CUSTOM_OPTIONS | Environment variable, allows command line options to be provided to BaseX |
| 6   | Ant   | basex.custom.options | Property, allows command line options to be provided to BaseX |


| No. | TYPE | VALUE | DESCRIPTION |
| --- | ---- | ----- | ----------- |
| A   | XSpec | xquery-requires-saxon | `xspec-test` PI value used for those tests that will only run with Saxon |
| B   | XSpec | xquery-requires-basex | `xspec-test` PI value used for those tests that will only run with BaseX |
| C   | XSpec | XQUERY_WITH_SAXON | Bats test `ifdef` value used for those tests that will only run with Saxon |

## Configuration
### CLI
The precedence order is:
- `-processor` value which can be 'saxon' or 'basex' in any case
- `XQUERY_PROCESSOR` is used if `-processor` is not set and can be 'saxon' or 'basex' in any case
- finally, the default, as per the current version, is Saxon

### Ant
The order is:
- `xspec.xquery.processor` value which can be 'saxon' or 'basex' in any case
- finally, the default, as per the current version, is Saxon

### XML Calabash
- `processor` value, which can be `saxon` or `basex` in any case
- the value of the `default-xquery-processor` in the XML Calabash configuration file
- the XML Calabash default of `saxon`

## Functionality
| Capability     | CLI | Ant | XML Calabash |
| -------------- | --- | --- | ------------ |
| `@measure-tme` | Yes | Tes | Yes          |
| `stack-trace`  | Yes | Yes | Yes          |
| BaseX options  | Yes | Yes | TBD          |


## Commands
### Run XQuery test with BaseX using CLI and an environment variable
CLI (Windows)
```batch
SET BASEX_JAR=C:\path\to\BaseX.jar
SET XQUERY_PROCESSOR=basex
xspec.bat -q xxx.xspec
```

### Run XQuery test with BaseX using CLI and a command option
CLI (Windows)
```batch
SET BASEX_JAR=C:\path\to\BaseX.jar
xspec.bat -q -processor basex xxx.xspec
```

### Run XQuery test with BaseX with Ant
Ant
```batch
-Dxspec.basex.classpath=C:\path\to\BaseX.jar
-Dxspec.xquery.processor=basex
```

## Run internal XSpec tools
**End-to-End** to generate expected result using BaseX with XQuery

The tests which are only run with BaseX should to be in their own directory for simplicity, otherwise all XQuery tests in the `cases` directory will be run with BaseX.
```batch
test\end-to-end\generate-expected.cmd -Dcases.dir=basex-cases -Dxspec.xquery.processor=basex
```

**End-to-End** to run tests using BaseX with XQuery

Note: `-Dxspec.basex.classpath="%BASEX_JAR%"` is set in `run-e2e-tests.cmd/sh`.
```batch
test\end-to-end\run-e2e-tests.cmd -Dxspec.xquery.processor=basex
```
NOTE: end-to-end coverage tests only work with XSLT so BaseX is not relevant

**XSpec Tests**

Note: `-Dxspec.basex.classpath="%BASEX_JAR%"` is set in `run-e2e-tests.cmd/sh`.
```batch
test\run-xspec-tests-ant.cmd -Dxspec.xquery.processor=basex
```

**Bats Tests**

Note: there is currently no way of only running XQuery tests.

Use Saxon:
```batch
test\run-bats.cmd
```
or
```batch
SET ANT_OPTIONS="-Dxspec.xquery.processor=saxon"
SET XQUERY_PROCESSOR=saxon
test\run-bats.cmd
```
Use BaseX
```batch
SET ANT_OPTIONS="-Dxspec.xquery.processor=basex"
SET XQUERY_PROCESSOR=basex
test\run-bats.cmd
```




