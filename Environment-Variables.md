...

_**TODO **_need to understand how to do footnotes - this is my current attempt

_**NEW**_: add

| Environment Variable | Description |
| -------------------- | ----------- |
| XMLCALABASH_CONFIG | (##New in v4.0##) XML Calabash 3 configuration file used when testing XProc. Note: The configuration file cannot contain any Saxon options - specify these using the `SAXON_CUSTOM_OPTIONS` environment variable. |
| SCHXSLT2_TRANSPILER<sup>[2](#footnote2)</sup> | (**New in v4.0**) Location of the SchXslt2 `transpile.xsl` stylesheet to use instead of the one packaged with XSpec. |

_**NEW**_: updated with link to footnote 2

| Environment Variable | Description |
| -------------------- | ----------- |
| SCHEMATRON_XSLT_INCLUDE<sup>[2](#footnote2)</sup> | Location of an XSLT stylesheet to use for the first step of compiling a Schematron schema. The default is the built-in include.xsl. |
| SCHEMATRON_XSLT_EXPAND<sup>[2](#footnote2)</sup> | Location of an XSLT stylesheet to use for the second step of compiling a Schematron schema. The default is the built-in expand.xsl. |
| SCHEMATRON_XSLT_COMPILE<sup>[2](#footnote2)</sup> | Location of an XSLT stylesheet to use for the third step of compiling a Schematron schema. The default is the built-in compile-for-svrl.xsl. |

_**NEW**_: footnote

## Footnotes
2. <a name="footnote2" />: SCHXSLT2_TRANSPILER cannot be used when SCHEMATRON_XSLT_* are set, and visa versa.