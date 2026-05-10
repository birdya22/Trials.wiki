_**NOTE:**_ At the bottom add the XML Calabash 3 option in the text and as a bullet


By default, Saxon-specific URI query parameters including `strip-space` are not recognized. To enable the query parameters, you need to enable a Saxon-specific configuration option, [`RECOGNIZE_URI_QUERY_PARAMETERS`](https://www.saxonica.com/documentation/index.html#!configuration/config-features). To configure Saxon-specific configuration options, you can use the `SAXON_CUSTOM_OPTIONS` environment variable (for command line), `saxon.custom.options` property (for Ant), or `cc:saxon-configuration-property` element (for XML Calabash 3). For example,


- XML Calabash 3

Add the Saxon option in the Configuration file.

```xml
<cc:xml-calabash xmlns:cc="https://xmlcalabash.com/ns/configuration">
   <cc:saxon-configuration-property
       name="http://saxon.sf.net/feature/recognize-uri-query-parameters"
       value="true" />
</cc:xml-calabash>
```

