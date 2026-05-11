## Contents
- [Introduction](Running-with-XProc#Introduction)
- [XSpec XProc Ports and Options](Running-with-XProc#XSpec-XProc-Ports-and-Options)

## Introduction

The following XProc pipelines are used for the different XSpec tests:
- XSLT - `src/xproc3/run-xslt.xpl`
- XQuery - `src/xproc3/run-xquery.xpl`
- Schematron - `src/xproc3/schematron-xqs/run-schematron-xqs.xpl`
- XProc - `src/xproc3/xproc-testing/run-xproc.xpl`

## Configuration

## XML Calabash 3 Options
XML Calabash 3 run options can be used to specify configuration options that are used when running XSpec tests. The main ones of interest for XSpec users are:

| Name | Description |
| ---- | ----------- |
| `--configuration` | Identifies a configuration file which can include Saxon settings. |
| `--line-numbering` | Preserves line numbers in parsed documents, which may mean that line numbers appear in XSpec results. |
| `--catalog`[¹](#Footnotes) | Identifies a single XML catalog file. The option can be specified multiple times if there are multiple XML catalog files. |


## Ports and Options
The XProc ports are listed below:
| Name   | Type   | Description |
| ----   | ----   | ----------- |
| `source` | input  | Name of XSpec test file. **Required**. |
| `result` | output | File path of the test result HTML. **Required**. |
| `junit`  | output | File path of the test result JUnit XML. **Optional**. |
 

The XProc options for XSpec are listed below.

| Name | Description |
| ---- | ----------- |
| `xspec-home`[¹](#Footnotes) | Location of the XSpec installation. This must use forward slashes, even on Windows, and must end in a forward slash e.g., `c:/xspec/`. Either this, or a XML catalog, must be specified. |
| `force-focus` | The value `#none` (case sensitive) removes focus from all the scenarios. Optional. |
| `html-report-theme` | Color palette for HTML report, such as `blackwhite` (black on white), `whiteblack` (white on black), or classic (earlier green/pink design). Defaults to `blackwhite`. |
| `inline-css` | If `'true'`, the HTML report embeds CSS. Use `'true'` when serializing to a file that you want to be self-contained. If `'false'`, the HTML report links to external CSS files. Use `'false'` when you are processing the unserialized document within XProc or want a smaller file. Defaults to `'true'`. |
| `junit-enabled` | Whether to output a JUnit report. Values are `'true'` and `'false'`. Defaults to `'false'`. The report is output on the `junit` port. |

## Footnotes
1. Either the XSpec option `xspec-home` or the XML Calabash `catalog` option must be provided. `xspec-home` has precedence over `--catalog`.
