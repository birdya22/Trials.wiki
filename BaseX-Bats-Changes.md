# BaseX Bats Changes

This lists the changes to Bats tests to support running XQuery tests with both Saxon and BaseX.

- Saxon returns 2 and BaseX returns 1 when errors occur. So the only way to accommodate both is to say the return value is not 0.
  - In `xspec.bats` the following is used to test the status `[ "$status" -eq 1 ]` so this can be changed to `[ "$status" -ne 0 ]`.
  - The Bats FAQ recommends `you should use assert_success/assert_failure instead of [ “$status” -eq 0 ] for return code checks.` XSpec doesn't use these asserts. I'm not proposing to start now.
  - In `stub.cmd` I created a variant of `:verify_retval`, called `:verify_retval_not_0`.
- Error messages produced by Saxon and BaseX differ. The changes check the common aspects.
- For XQuery, Saxon splits long error messages over multiple lines and BaseX produces a single line. Only the first line Saxon outputs can be used.
  - this affects the `Boolean @test ...` and `Non-boolean @test ...` cases. Although the 2nd and 3rd lines of the Saxon output aren't checked the important part of the message is in the first line. For Saxon the complete message is still checked in the XSLT tests.
- BaseX outputs `fn:trace` values in a different order to Saxon
  - I've accommodated both in a regex
  - In BaseX version 13 the values come out in the same order as Saxon, so the regex can be simplified when BaseX 13 is supported.
- The test case 'invoking xspec for XQuery with SAXON_CUSTOM_OPTIONS' only works with Saxon. For simplicity I've changed `XQuery` to `xquery` so that it doesn't run with BaseX.
- In the test case `XQuery selecting nodes without context should be error (CLI) #423` in `xspec.bats`  I haven't updated the regex because I don't understand what it is currently doing

## Other Comments
- I ran tests locally on Windows using Saxon 12.10, Saxon 13.1, BaseX 12.4 and a development version of BaseX 13.
- I ran the tests with Saxon 13.1 and was surprised to find that the XQuery tests with `ifdef="SAXON_BUG_7127_FIXED"` failed
  - The Saxon website says [7127](https://saxonica.plan.io/issues/7127) is closed and the release announcement for 13.1 also says it is closed.
  - `run-bats.cmd` only unsets the variable for version 13.0 so the tests ran with Saxon 13.1.
- For consistency should all tests that return a non-zero retval be changed to check it is not zero, rather than a specific value?

The changes are in the zip file. 
I haven't tested the `xspec.bats` changes.


## BaseX 13 Issue
While looking at the BaseX 13 changelog I noticed the following [option](https://docs.basex.org/13/Options):
> Added: TRUSTEXTERNAL: Default for the trust-external option of XQuery functions.

I had a look at the QT4 spec for [fn:doc](https://qt4cg.org/specifications/xpath-functions-40/Overview.html#func-doc) which says:
>  An option trust-external has been added, to indicate whether documents are allowed to contain references to external entities (including an external DTD). In the interests of security, the option is false by default: this represents a backwards incompatibility.

This made me wonder whether the `catalog` tests which current fail due to Saxon issue 7127 would be affected by this in BaseX 13.
I amended the test so it didn't need a catalog and ran it with BaseX 13 and got this error:
> Stopped at local:scenario1#0 (L:/XSpec/Trials/RunXSpecTest/xspec/he-13.1/catalog-01_query-compiled.xq, 46/4):
[FODC0016] Call is untrusted (check the function options): file:///K:/xSpec/4.1.2-BaseX/test/catalog/01/example.dtd; enable 'trust-external' or disable 'dtd'.

Being able to set `BASEX_CUSTOM_OPTIONS=-O TRUSTEXTERNAL=true` does overcome this problem, so another reason for supporting `BASEX_CUSTOM_OPTIONS`.
