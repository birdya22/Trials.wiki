## Writing Tests for XProc
XSpec tests for XProc are written in an XML document that adheres to the RelaxNG schema [xspec.rnc](https://github.com/xspec/xspec/blob/master/src/schemas/xspec.rnc).

## x:description
The root element of a test file is x:description.

To test a XProc pipeline, the `x:description` element must have `@xproc` attribute which specifies the path to the XProc file to test. For example:

```
<x:description xmlns:x="http://www.jenitennison.com/xslt/xspec"
               xproc="filename.xpl">
```

## x:scenario
Tests are defined using x:scenario elements. Each scenario should have a label that describes it.

```
<x:scenario label="description">
```

Scenarios can be [nested](https://github.com/xspec/xspec/wiki/Nesting-Scenarios), shared, [focused, or pending](https://github.com/xspec/xspec/wiki/Focusing-Your-Efforts).

When the test file is executed by XSpec, each scenario will be evaluated by using the XProc pipeline to run the specified step and then checking the result to find out if the result matches the expectations.

## x:call
The `x:call` element is used to define the step to be called.
Input port values are supplied using the `x:input` element and options are supplied using the `x:option` element.

```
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

## x:option

## x:expect


## x:import
Scenarios can be imported from a separate file. This allows more flexibility for organizing your test cases. To import scenarios from another file use the `x:import` element and specify the XSpec file to import using the @href attribute:

```
<x:import href="filename.xspec" />
```
