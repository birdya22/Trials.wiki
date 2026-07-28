# Automating Creation of Bats Tests
XSpec has separate files for Windows and Linux/macOS Bats tests. Currently it means that people have to be able to create a test using both Windows and Linux/macOS scripting languages and have an environment in which to test both.   
The number of steps to verify the output of the tests is not that great and in general are re-used multiple times. So I thought that it would be reasonably straight forward to be able to create the tests and the verification steps for both platforms from a XML definition of the interfaces, including the verification steps, and a XML definition of the tests themselves, and what they should verify.   
The data for this is all based on 4 variables:
- environment/interface - how the tests are run - Ant, CLI, XML Calabash
- test type - XSLT, XQuery, Schematron, XProc
- processor - the application which is used to execute the tests - Saxon, BaseX, XQS, XML Calabash, XSLT (for Schematron, which means Saxon)
- platform - whether the test is for Windows or Linux/macOS
 
## Interfaces
This is generally static and will only change when an interface or option changes, or potentially changes are needed to the verification checks that are performed.   
The way of defining options varies with each different environment so there is no commonality between the interfaces (although there is general commonality of options). Within an interface, common options for `test type/processer` are grouped together and individual options for `test type/processer` are separate. Allowed values and default values are defined.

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
         <option name="xspec.html.report.theme" values="classic,blackwhite,whiteblack" default="blackwhite"/>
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
For most of the options a check, or verification, step is included for different values of the option. The checks are platform specific, and currently have a `@type` attribute defined (which is not currently used). This is an example for `xspec.junit.enabled` with checks for `true` and `false`.   
The actual script is wrapped in a `<text>` element to give control of whitespace when generating the output.   
Replacement values are defined by '_' at the start and end e.g. `_TEST_FILE_`.
 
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
These checks can apply to multiple environments, as seen below.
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
```xml
<test-details>
  ...
  <detail file-name="escape-for-regex" file-directory="../tutorial/">
    <result>passed: 5 / pending: 0 / failed: 1 / total: 6</result>
  </detail>
  ...
</test-details>
```
### Tests
```xml
<test>
  ...
  <test name="Ant failures with fail set and Coverage (XSLT)"
        env="ant" type="xslt" processor="saxon"
        file-name="escape-for-regex" file-directory="../tutorial/" retval="1">
    <option name="xspec.coverage.enabled" value="true" />
    <option name="xspec.fail" value="true" />
    <check type="interface" name="xspec.fail" value="failed" />
  </test>
  ...
</tests>
```

There are some more detailed things that need documenting.
