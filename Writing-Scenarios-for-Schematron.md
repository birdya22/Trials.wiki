_**NEW:**_ Replacement for the Global x:param section

### Global x:param

Parameters that are specified in the global `x:param` elements are passed into the Schematron compilation.

Parameters in XQS are not in a namespace, whereas parameters in SchXslt are in the `http://dmaus.name/ns/2023/schxslt` namespace.

If you are testing a Schematron that has multiple phases, you can specify a particular Schematron phase to be tested by adding a x:param element with a `@name` attribute of 'phase' (plus any required namespace) and provide the name of the phase. For example:

**XQS**

```xml
<x:description xmlns:x="http://www.jenitennison.com/xslt/xspec"
               schematron="filename.sch">
  <x:param name="phase">thephase</x:param>
```

**SchXslt2**
```xml
<x:description xmlns:x="http://www.jenitennison.com/xslt/xspec"
               schematron="filename.sch">
  <x:param name="Q{http://dmaus.name/ns/2023/schxslt}phase">thephase</x:param>
```
