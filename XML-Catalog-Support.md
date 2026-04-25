...

## Prerequisites
Using XML Catalogs with XSpec requires a XML Resolver. There are at least 2 implementations:
- the [Apache Commons XML Resolver](https://xerces.apache.org/xml-commons/components/resolver/)
- the [XML Resolver Project](https://www.xmlresolver.org/index.html)

The XML Resolver Project implementation is included in the XML Calabash 3 package and will be used automatically when using XML Calabash 3 by itself, or with command scripts.

In all other cases the Apache Commons XML Resolver must be used. In particular, it must be used when using XML Calabash 3 via Ant:
`https://repo1.maven.org/maven2/xml-resolver/xml-resolver/1.2/xml-resolver-1.2.jar`
  




...

NEW: section for XProc

# Using XML Catalog with XML Calabash 3
## Specifying XML resolver for XML Calabash 3
There is no need to specify a XML resolver jar as it is included in the XML Calabash 3 package.

## Specify XML Catalog files for XML Calabash 3
The location of the XML catalog can be provided using the XML Calabash 3 `--catalog` option. Each catalog file has to be specified in a separate `--catalog` option. An alternative is to define the catalog files in the XML Calabash 3 configuration file.

XML Calabash 3 will pick up the default catalog file in the directory XSpec is run from. By default this is `catalog.xml`.

## XML Calabash 3 Example

Windows:

```
java -jar C:\path\to\xmlcalabash-app-3.x.y.z.jar ^
     --catalog:test\catalog\01\catalog-public.xml ^
     --catalog:test\catalog\01\catalog-rewriteURI.xml ^
     --input:source=test\catalog\catalog-01_xproc.xspec ^
     --output:result=test\catalog\xspec\catalog-01_xproc-result.html ^
     src\xproc3\xproc-testing\run-xproc.xpl
```

Linux/macOS:
