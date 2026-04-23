## Contents
- [Introduction](Running-with-XProc#Introduction)
- [XProc Ports and Options](Running-with-XProc#XProc-Ports-and-Options)

## Introduction

The following XProc pipelines are used for the different XSpec tests:
- XSLT - src/xproc3/run-xslt.xpl
- XQuery - src/xproc3/run-xquery.xpl
- Schematron - src/xproc3/schematron-xqs/run-schematron-xqs.xpl
- XProc - src/xproc3/xproc-testing/run-xproc.xpl

## Configuration


## XProc Ports and Options
The XProc ports are listed below:
| Type | Name | Description |
| ---- | ---- | ----------- |
| input | source | Name of XSpec test file. Required. |
| output | result | File path of the test result HTML. Required. |
| output | junit | File path of the test result JUnit XML. Optional. |
 


The XProc options for XSpec are listed below.

| Name | Description |
| ---- | ----------- |
| xspec-home | Location of the XSpec installation. This must use forward slashes, even on Windows, and must end in a forward slash e.g. c:/xspec/. Either this, or a XML catalog, must be specified. |
| force-focus | The value `#none` (case sensitive) removes focus from all the scenarios. Optional. |
| html-report-theme | Color palette for HTML report, such as `blackwhite` (black on white), `whiteblack` (white on black), or classic (earlier green/pink design). Defaults to `blackwhite`. |
| junit-enabled | Whether to output a JUnit report. Values are 'true' and 'false'. Defaults to 'false'. The report is output on the `junit` port |
