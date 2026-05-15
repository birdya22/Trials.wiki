_**NEW:**_ Updated first paragraph which adds more details about the error variables for XProc users who might not be familiar with XSLT.

With `<x:scenario catch="yes">`, its descendant-or-self scenarios will catch dynamic errors when invoking the tested module. Error details are collected in `$x:result?err` as a map. The keys in the map are based on the error variables defined for the XSLT/XQuery `try/catch` functionality, namely:
- `code`
- `description`
- `value`
- `module`
- `line-number`
- `column-number`
- `additional`

For example, `$x:result?err?code` stores the `code` value.

If the tested module didn't throw an error, `$x:result` contains its return items intact as usual.





_**NEW:**_ New section about XProc

## XProc Errors (including `p:error`)
`@catch="yes"` catches `<p:error>` in the same way as the other dynamic errors.

`$x:result?err` contains data captured from the error, where it exists.

The `$x:result?err?value` contains a copy of the actual XProc error document.

To obtain line and column numbers, you might need to enable line numbering for the XProc step.
