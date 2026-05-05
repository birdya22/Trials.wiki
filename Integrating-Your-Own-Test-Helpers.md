_**NEW:**_ XProc example at the top

XProc:

```xml
<x:description ...>
	<x:helper xproc="test-helper.xpl" />
```

and then the public functions or the global variables implemented in helper.xsl (XSLT) or helper.xqm (XQuery), or the public steps and static library options (XProc) can be used in XSpec.

## XSLT and XQuery
...

_**NEW:**_ New section for XProc

## XProc
If a test requires management of whitespace, you may write a helper step, `test-helper:remove-whitespace-only-text` in `test-helper.xpl`:

```xml
<p:declare-step type="test-helper:remove-whitespace-only-text">
    <p:input port="source"/>
    <p:output port="result"/>
    <p:delete match="descendant::text()[normalize-space() => not()]"/>
</p:declare-step>
```

and use it in `x:expect/@select`:

```xml
<x:description>
  <x:helper xproc="test-helper.xpl" />
  <x:scenario label="...">
    ...
    <x:expect label="No whitespace-only text nodes."
               port="result" href="expect.xml"
              select="test-helper:remove-whitespace-only-text(.)?result" />
```

XSLT test helpers can be used when testing XProc, but XQuery test helpers are ignored.
  