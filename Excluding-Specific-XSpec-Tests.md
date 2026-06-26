# Excluding Specific XSpec Tests


## Bats Tests
Add an `ifdef` value in the `<case>` element e.g.:
- `<case ifdef="SAXON_BUG_4696_FIXED" name="invoking xspec with TEST_DIR creates files in TEST_DIR (Schematron)">`
- `<case ifdef="SAXON_BUG_7127_FIXED" name="Ant with catalog file path (Schematron)">`

The `ifdef` value equates to an Environment Variable, and if the environment variable is set then the test runs.

The `ifdef` value can be a space separated list of names e.g.:
- `<case ifdef="BASEX_JAR XMLCALABASH3_JAR XMLCALABASH3_DIR" name="XProc 3 harness with catalog file URI (Schematron via XQS)">`

Where the `ifdef` value contains a sequence, all environment variables have to be set for the test to run.

## XSpec Tests
Add a `xspec-test` PI in the `.xspec` file with a name. The name has to be a single value e.g. `<?xspec-test require-xspec-issue-7127-fixed?>`.

There can be multiple `xspec-test` PIs in the file, in which case they all have to be true for the test to run.

## Code/Coverage Tests
Tests cannot be excluded from the end-to-end tests.

 