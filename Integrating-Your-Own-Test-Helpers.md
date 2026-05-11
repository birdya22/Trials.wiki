_**NEW:**_ XProc example after the XQuery one and an update to the following sentence. Then a new heading for XSLT and XQuery.

XProc:

```xml
<x:description ...>
	<x:helper xproc="test-helper.xpl" />
```

and then the public functions or the global variables implemented in helper.xsl (XSLT) or helper.xqm (XQuery), or the public steps and static library options (XProc) can be used in XSpec.

## XSLT and XQuery
...

_**NEW:**_ New section for XProc (uses the whitespace helper as the example)

## XProc
For example, if a test requires management of whitespace, you may write a helper step, `test-helper:remove-whitespace-only-text` in `test-helper.xpl`:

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
    <x:expect label="Matches expect.xml after removal of whitespace-only text nodes."
              port="result"
              href="expect.xml"
              select="test-helper:remove-whitespace-only-text(.)?result" />
```

XSLT test helpers can also be used when testing XProc, but XQuery test helpers are ignored.

The test runner imports your helper modules, which can be used in XPath expressions in:
- `@select` attributes
- `@test` attributes
- text value templates (TVTs)
- attribute value templates (AVTs), outpside of `<p:document>`





  