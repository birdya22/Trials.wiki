...

## Prerequisites
Using XML Catalogs with XSpec requires a XML Resolver. There are at least 2 implementations:
- [XML Resolver Project](https://www.xmlresolver.org/index.html)
- [Apache Commons XML Resolver](https://xerces.apache.org/xml-commons/components/resolver/)

The XML Resolver Project implementation is included in the XML Calabash 3 package and will be automatically used when using XML Calabash 3, except when testing XProc with Ant.

In all other cases the Apache Commons XML Resolver must be used. In particular, it must be used when testing XProc with Ant:

`https://repo1.maven.org/maven2/xml-resolver/xml-resolver/1.2/xml-resolver-1.2.jar`
  
## Specifying XML Catalog files
### With the Apache Commons XML Resolver

...current text...

### With the XML Resolver Project
When you specify XML Catalog files, their file paths may be absolute or relative. Relative paths are relative to the current directory.

Multiple XML Catalog files are specified by individual `--catalog` options, or `cc:catalog` entries in the XML Calabash 3 configuration file.

## Examples
- Using XML Catalog with xspec.bat and xspec.sh
  - Specifying XML Resolver jar for xspec.bat and xspec.sh
    - SAXON_CP
    - SAXON_HOME
  - Specifying XML Catalog files for xspec.bat and xspec.sh
    - -catalog
    - XML_CATALOG
- Using XML Catalog with Ant
  - Specifying XML Resolver for Ant
  - Specifying XML Catalog files for Ant
- Using XML Catalog with XML Calabash 3
  - Specifying XML resolver for XML Calabash 3
  - Specify XML Catalog files for XML Calabash 3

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
