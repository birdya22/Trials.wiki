_**NEW:**_ Updated first paragraph which adds more details about the error variables for XProc users who might not be familiar with XSLT.

With `<x:scenario catch="yes">`, its descendant-or-self scenarios will catch dynamic errors when invoking the tested module. Error details are collected in `$x:result?err` as a map. The keys in the map are based on the error variables defined for the XSLT `catch` element, namely:
- code
- description
- value
- module
- line-number
- column-number

For example, $x:result?err?code stores the code value.

If the tested module didn't throw an error, $x:result contains its return items intact as usual.


_**NEW:**_ New section about XProc

## XProc Errors (including `p:error`)
`@catch="yes"` catches `<p:error>` in the same way as the other dynamic errors.

`$x:result?err` contains data captured from the exception in the `code`, `column-number`, `description`, `line-number`, `module` and `value` keys, where it exists.

Note that the `$x:result?err?value` contains a copy of the actual XProc exception.

Note that line and column numbers may only be present if line numbering is enabled for the XProc step.