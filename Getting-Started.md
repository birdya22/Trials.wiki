...

**_NOTE_**: new output. Existing uses Saxon 10.9.

_**NOTE**_: I manually changed the version to 4.0.1


```console
Creating XSpec Directory at tutorial/xspec...

Creating Test Runner...
XSpec v4.0.1
Checking for deprecated Saxon versions: Passed

Running Tests...
Testing with SAXON HE 12.9
No escaping
Must not be escaped at all
Test simple patterns
..When encountering parentheses
escape them.
..When encountering a whitespace character class
escape the backslash
result should have one more character than source
When processing a list of phrases
All phrase elements should remain
Strings should be escaped and status attributes should be added
      FAILED

Formatting Report...
passed: 5 / pending: 0 / failed: 1 / total: 6
Report available at tutorial/xspec/escape-for-regex-result.html
Done.
```


**_NOTE_**: added '.xsl' for 'escape-for-regex-compiled'

- escape-for-regex-compiled.xsl: the compiled XSpec test.


**_NOTE_**: new XProc 3 bullet for the end of the page

- By default, running XSpec with [XProc 3](Running-with-XProc#run-an-xspec-test-with-xproc-version-3) generates only end-user files, meaning that temporary files do not clutter up your project folders.

