## Prerequisites
First, do this:

Download the latest XML Calabash xmlcalabash-3.0.*.zip file from https://codeberg.org/xmlcalabash/xmlcalabash3/releases and unzip it locally.
Set an environment variable `XMLCALABASH3_JAR` to the path to `xmlcalabash-app-3.0.45.jar` (or latest available version)
Next, use any of the following ways to run an XSpec test for XProc. The sample commands use Windows syntax, and they assume you issue the command from the root of the XSpec repository.

### Option 1: Run with XML Calabash
```
java ^
     -jar %XMLCALABASH3_JAR% ^
     --input:source=tutorial/xproc/xproc-testing-demo.xspec ^
     --output:result=tutorial/xproc/xproc-testing-demo-xprocresult.html ^
     src/xproc3/xproc-testing/run-xproc.xpl
```

### Option 2: Run with a command script

```
set SAXON_CP=%XMLCALABASH3_JAR%
bin\xspec.bat -p tutorial\xproc\xproc-testing-demo.xspec
```

### Option 3: Run with Ant

```
set SAXON_CP=%XMLCALABASH3_JAR%
ant -lib %SAXON_CP% ^
    -Dxspec.xmlcalabash.classpath=%XMLCALABASH3_JAR% ^
    -Dtest.type=p ^
    -Dxspec.xml=tutorial\xproc\xproc-testing-demo.xspec ^
    -Dxspec.fail=false
```

### Option 4: Run with an Oxygen transformation scenario
Clone this repo. Alternatively, download the ZIP-file for this repo and unzip it locally.
Set an environment variable XMLCALABASH3_JAR to the path of your local XML Calabash 3 xmlcalabash-app-3.0.*.jar file (along with any other jar files that are needed to execute the step you are testing).
In Oxygen, open the clone's xspec.xpr project file.
Apply Oxygen's Run XSpec Test transformation scenario to the XSpec test you want to run.

### Option 5: Incorporate run-xproc.xpl into your own XProc pipelines
You're mostly on your own, but feel free to look at the pipelines set up to run all the XSpec tests in a particular test directory. One is for tests expected to run smoothly, and one is for tests expected to raise errors.

[run-xproc-cases.xpl](https://github.com/galtm/xspec/blob/xspec-testing-xproc/test/xproc/run-xproc-cases.xpl)
[run-xproc-error-cases.xpl](https://github.com/galtm/xspec/blob/xspec-testing-xproc/test/xproc/run-xproc-error-cases.xpl)

