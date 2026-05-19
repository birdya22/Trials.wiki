# Running with BaseX

_**NOTE:**_ New start of the page before `XProc 3` heading. I've removed the focus on BaseX variants used with XProc1

## Introduction

[BaseX](https://basex.org/) is an open source XML database engine and XPath/XQuery 4.0 processor. Running XSpec tests with BaseX can be done using xspec.bat/xspec.sh, Ant or an XProc 3 implementation.

## Running with `xspec.bat`/`xspec.sh`
```
        SET XQUERY_PROCESSOR=basex
        SET BASEX_JAR=c:\path\to\basex.jar
        xspec.bat -q tutorial\xquery-tutorial.xspec
```

## Running with Ant

```
        -Dtest.type=q ^
        -Dxspec.basex.classpath="%BASEX_JAR%" ^
        -Dxspec.xquery.processor=basex ^
```

_**NOTE:**_ Updated intro with text from beginning.

## XProc 1
The XSpec distribution has dedicated XProc 1 harnesses for BaseX, described next.

BaseX can be run as [standalone](https://docs.basex.org/main/Command-Line_Interface), [web application](https://docs.basex.org/main/Web_Application), [database server](https://docs.basex.org/main/Database_Server), or [GUI application](https://docs.basex.org/main/Graphical_User_Interface).