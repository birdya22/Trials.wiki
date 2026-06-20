# Excluding Specific XSpec Tests


## Bats Tests
Add an `ifdef` value in the `<case>` element. The `ifdef` value can be a space separated list of names e.g.:
- `<case ifdef="SAXON_BUG_4696_FIXED" name="invoking xspec with TEST_DIR creates files in TEST_DIR (Schematron)">`
- `<case ifdef="SAXON_BUG_7127_FIXED" name="Ant with catalog file path (Schematron)">`

The `ifdef` value equates to an Environment Variable, and if the environment variable is set then the test runs.

## XSpec Tests
Add a `xspec-test` PI in the `.xspec` file with a name. the name has to be a single value e.g. `<?xspec-test require-xspec-issue-7127-fixed?>`.

## Code/Coverage Tests

 