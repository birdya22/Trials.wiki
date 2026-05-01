## Writing Tests for XProc
XSpec tests for XProc are written in an XML document that adheres to the RelaxNG schema [xspec.rnc](https://github.com/xspec/xspec/blob/master/src/schemas/xspec.rnc).

## x:description
The root element of a test file is x:description.

To test a XProc pipeline, the `x:description` element must have `@xproc` attribute which specifies the path to the XProc file to test. For example:

```xml
<x:description xmlns:x="http://www.jenitennison.com/xslt/xspec"
               xproc="filename.xpl">
```

## x:scenario
Tests are defined using x:scenario elements. Each scenario should have a label that describes it.

```xml
<x:scenario label="description">
```

Scenarios can be [nested](https://github.com/xspec/xspec/wiki/Nesting-Scenarios), shared, [focused, or pending](https://github.com/xspec/xspec/wiki/Focusing-Your-Efforts).

When the test file is executed by XSpec, each scenario is evaluated by using the XProc pipeline to run the specified step and then checking the result to find out if the result matches the expectations.

## x:call
The `x:call` element is used to define the step to be called.
Input port values are supplied using the `x:input` element and options are supplied using the `x:option` element.

```xml
<x:call step="eg:demo">
   <x:input port="source">
      <doc>Sample document</doc>
   </x:input>
   <x:input port="id-data">
      <element-with-id xml:id="a123"/>
   </x:input>
   <x:option name="wrapper" select="QName('','outermost')"/>
</x:call>
```

## x:input
The `x:input` element is used to define documents for an input port on the step being called.
It must specify the port name in the `@port` attribute.
The `@as` attribute can be set to define the type of documents in the `x:input` element.
The documents can be specified in a number of ways:
- with the `@href` attribute
- with the `@select` attribute
- with embedded content
- with child `p:document` elements

To supply multiple documents using `x:input` you can:
- have more than 1 `p:document` child element
- embedded a sequence of multiple nodes
- use a `@select` that evaluates to a sequence of multiple nodes

**_NOTE:_** these cannot be combined.

## x:option
The `x:option` element is used to define a value for an option on the step being called.

## p:document
The `p:document` element is the XProc `p:document` element. It is not in the XSpec namespace.
The element is executed by the XProc processor, not by XSPec, which offers the following functionality:
- documents loaded via the `@href` attribute have properties defined by the XProc processor, in particular the `content-type`. The XProc processor generally determines the `content-type` based on the file extension e.g. `stylesheet.xsl` would have a `content-type` of `application/xslt+xml` but if the same document was passed to the XProc processor using `x:input href="stylesheet.xsl` the XProc processor receives the document data and the `content-type` would be `application/xml`.
- line numbering can be turned on or off for the document e.g. if line numbering is turned off by the configuration file it can be turned on for the document, which could be beneficial if validating the document in the XProc step as line and column numbers are likely to be available if any errors occur.
- XProc variables, defined in the XProc pipeline file can be used, but XSpec variables, such as `$x:xspec-uri` cannot be used.

### Setting `line-numbering`
Line numbering is set using the `@parameters` attribute as a `map{}`. The map value can be specified using a namespace prefix or an expanded QName as shown below:
```
<p:document href="stylesheet.xsl" parameters="map{'cx:line-numbering':true()}" />
<p:document href="stylesheet.xsl" parameters="map{'Q{http://xmlcalabash.com/ns/extensions}line-numbering':true()}" />
```

## x:expect

## x:helper
`x:helper` allows you to integrate your own test helper modules into the test runner. For example, you can write one or more x:helper lines like this

```xml
<x:description ...>
  <x:helper xproc="helper.xpl" />
  ...
```

and then the public steps, or the static options in a library, can be used in XSpec.
Note: The test helper steps and static options are only available within the `x:expect` elements.

XSLT test helpers can also be used when testing XProc, [see](Integrating-Your-Own-Test-Helper). 

## x:import
Scenarios can be imported from a separate file. This allows more flexibility for organizing your test cases. To import scenarios from another file use the `x:import` element and specify the XSpec file to import using the @href attribute:

```xml
<x:import href="filename.xspec" />
```
