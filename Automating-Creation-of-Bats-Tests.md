# Automating Creation of Bats Tests
XSpec has separate files for Windows and Linux/macOS Bats tests. Currently it means that people have to be able to create a test using both Windows and Linux/macOS scripting languages and have an environment in which to test both.   
The number of different steps verifying the output of the tests is not that great and in general are re-used multiple times. So I thought that it would be reasonably straight forward to be able to create the tests and the verification steps for both platforms from a XML definition of the interfaces, including the verification steps, and a XML definition of the tests themselves, and what they should verify.

This would provide consistency for new tests and ensure that all relevant checks are done.   

The logic for this is based on 4 variables:
- environment/interface - how the tests are run - Ant, CLI, XML Calabash
- test type - XSLT, XQuery, Schematron, XProc
- processor - the application which is used to execute the tests - Saxon, BaseX, XQS, XML Calabash, XSLT (for Schematron, which means Saxon)
- platform - Windows or Linux/macOS
 
## Interfaces Data
This is generally static and will only change when an interface or option changes, or changes are needed to the verification checks that are performed.   
The way of defining options varies with each different environment so there is no commonality between the interfaces (although the options are generally common across the environments). Within an interface, common options for `test type/processer` are grouped together and individual options for `test type/processer` are separate.   
Allowed values and default values are defined when they exist.

This is an example of part of the Ant interface:
```xml
<interfaces>
   <interface name="ant">
      <test-type name="common" processor="common">
         <option name="xspec.xml"/>
         <option name="xspec.project.dir"/>
         <option name="clean.output.dir" values="true,false" default="false"/>
         <option name="xspec.fail" values="true,false" default="true"/>
         <option name="xspec.force-focus"/>
         <option name="xspec.properties"/>
         <option name="xspec.dir"/>
         <option name="xspec.html.report.theme"
                 values="classic,blackwhite,whiteblack" default="blackwhite"/>
         <option name="catalog"/>
         <option name="xspec.result.html"/>
         <option name="xspec.junit.enabled" values="true,false" default="false"/>
         <option name="xspec.result.junit"/>
      </test-type>
      <test-type name="xslt" processor="saxon">
         <option name="test.type" values="t,xslt"/>
         <option name="xspec.coverage.enabled" values="true,false" default="false"/>
         <option name="xspec.coverage.html"/>
      </test-type>
   </interface>
</interfaces>
```
For most of the options a check, or verification, step is included for different values of the option. The checks are platform specific (the  `@type` attribute is not currently used).   
This is an example for `xspec.junit.enabled` with checks for `true` and `false`.   
Each line of script is wrapped in a `<text>` element to give control of whitespace when generating the output.   
Replacement values are defined by '_' at the start and end e.g. `_TEST_FILE_` gets replaced by the `@file-name` attribute in the `<test>` element.
 
```xml
<option name="xspec.junit.enabled" values="true,false" default="false">
  <value value="true">
    <check type="file" platform="windows">
      <text>call :verify_exist "%TEST_DIR%\_TEST_FILE_-junit.xml"</text>
    </check>
    <check type="file" platform="linux">
      <text>[ -f "${test_dir}/_TEST_FILE_-junit.xml" ]</text>
    </check>
  </value>
  <value value="false">
    <check type="file" platform="windows">
      <text>call :verify_not_exist "%TEST_DIR%\_TEST_FILE_-junit.xml"</text>
    </check>
    <check type="file" platform="linux">
      <text>[ ! -f "${test_dir}/_TEST_FILE_-junit.xml" ]</text>
    </check>
  </value>
</option>
```

There are some cases where the required verification check is not directly related to a single option e.g. checking the report theme CSS value in a coverage report, and these verification checks are defined in a separate part of the structure. 
These checks can apply to multiple environments, as seen below in the `@env` attribute and may have a 'generic' name, rather than an  environment specific name.
```xml
<verifications>
  ...
  <verify name="coverage" value="blackwhite">
    <check type="contents" env="cli,ant,xml-calabash" platform="windows">
      ...
    </check>
    <check type="contents" env="cli,ant,xml-calabash" platform="linux">
      ...
    </check>
  </verify>
  <verify name="coverage" value="whiteblack">
    <check type="contents" env="cli,ant,xml-calabash" platform="windows">
      ...
    </check>
    <check type="contents" env="cli,ant,xml-calabash" platform="linux">
      ...
    </check>
  </verify>
  ...
</verifications>
```
## Tests
The tests file defines the Bats tests that should be generated.
The file contains 2 parts:
- details of the XSpec test file e.g. results, specific option values
- the tests

### XSpec Test File Details
The main data here is the expected result for this test i.e. the `passed / pending/ failed / total` line.   
Currently a single test file cannot have multiple results e.g. with, and without, `force-focus` set.
The `@file-directory` value uses forward slashes and these are retained for Windows tests (Windows accepts them, and it makes it easier not to have to convert them to back slashes).
```xml
<test-details>
  ...
  <detail file-name="demo-03" file-directory="../tutorial/schematron/">
    <result>passed: 10 / pending: 1 / failed: 0 / total: 11</result>
  </detail>
  ...
</test-details>
```
### Tests
```xml
<test>
  ...
  <test name="Ant with JUnit (Schematron XSLT)"
        env="ant" type="schematron" processor="xslt"
        file-name="demo-03" file-directory="../tutorial/schematron/" retval="0">
    <option name="test.type" value="schematron" />
    <option name="xspec.junit.enabled" value="true" />
  </test>
  ...
</tests>
```

There are some more detailed things that need documenting.

## Outputs
Note: checking the messages output by the test with`:verify_line` or `${lines}`, uses negative values i.e. lines from the end (it is easier to do this compared to working out the line number from the start).   
The following Windows test is produced:
```
<case name="Ant with JUnit (Schematron XSLT)">
    rem Running schematron with xslt using ant
    call :run ant ^
    -buildfile=../build.xml ^
    -lib "%SAXON_ANT_LIB%" ^
    -Dtest.type=schematron ^
    -Dxspec.junit.enabled=true ^
    -Dxspec.xml=%CD%\../tutorial/schematron/demo-03.xspec

    call :verify_retval 0
    call :verify_line -18 x "     [xslt] passed: 10 / pending: 1 / failed: 0 / total: 11"
    call :verify_exist "%TEST_DIR%\demo-03-result.html"
    call :verify_exist "%TEST_DIR%\demo-03-junit.xml"
</case>
```
And the following Linux/macOS test is produced:
```
@test "Ant with JUnit (Schematron XSLT)" {
    # Running schematron with xslt using ant
    myrun ant \
    -buildfile=../build.xml \
    -lib "${SAXON_ANT_LIB}" \
    -Dtest.type=schematron \
    -Dxspec.junit.enabled=true \
    -Dxspec.xml=${PWD}/../tutorial/schematron/demo-03.xspec

    [ "$status" -eq 0 ] 
    [ "${lines[${#lines[@]} - 18]}" = "     [xslt] passed: 10 / pending: 1 / failed: 0 / total: 11" ]
    [ -f "${test_dir}/demo-03-result.html" ]
    [ -f "${test_dir}/demo-03-junit.xml" ]
}

```