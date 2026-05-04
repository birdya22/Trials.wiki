_**NEW:**_ New section about XProc

## XProc Errors (including `p:error`)
`@catch="yes"` catches `<p:error>` in the same way as the other dynamic errors.

`$x:result?err` contains data captured from the exception in the `code`, `column-number`, `description`, `line-number`, `module` and `value` keys, where it exists.

Note that the `$x:result?err?value` contains a copy of the actual XProc exception.

Note that line and column numbers may only be present if line numbering is enabled for the XProc step.