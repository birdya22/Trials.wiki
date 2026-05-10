...

_**NOTE**_: addition to $x:result

For more information about the content when testing XProc see [Writing Scenarios for XProc](Writing-Scenarios-for-XProc#xexpect).


_**NOTE**_: added $x:document-properties, to come after $x:result.

## $x:document-properties
Starting in XSpec v4.0, when testing XProc, this predefined variable is available within the `@test` attribute of `x:expect` when a `@port` attribute is defined.
It contains the document properties for the specified output port (see the [XProc 3.1: An XML Pipeline Language specification](https://spec.xproc.org/3.1/xproc/#document-properties) for details).

It is a `map(*)` of the properties, with each key being a `QName`.

For example, the `content-type` property can be accessed like this:

```xml
<x:expect test="map:get($x:document-properties, xs:QName('content-type'))" ...
```

or

```xml
<x:expect test="$x:document-properties?(QName('','content-type'))" ...
```


