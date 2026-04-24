...

_**NOTE**_: Added first paragraph. 

_**NOTE**_: This page describes x:expect in general. Should it be moved to its own page?

## Introduction

This page describes writing scenarios for XSLT. There are also pages which describes writing scenarios for [XQuery](Getting-Started-with-XSpec-and-XQuery), [Schematron](Getting-Started-with-XSpec-and-Schematron) and [XProc 3](Getting-Started-with-XSpec-for-Testing-XProc).

The description of the behaviour of a stylesheet lives within an XSpec document, which should adhere to the [XSpec RELAX NG schema](https://github.com/xspec/xspec/blob/master/src/schemas/xspec.rnc). All elements are in the http://www.jenitennison.com/xslt/xspec namespace, which is bound to x in these examples.

The document element is a x:description element, whose stylesheet attribute holds a relative URI pointing to the stylesheet that the XSpec document describes.

The x:description element contains a number of x:scenario elements, each of which describes a particular scenario that's being tested. Each x:scenario element has a label attribute that describes the scenario in human language. For example: