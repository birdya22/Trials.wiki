...

_**NEW**_: add

| Environment Variable | Description |
| -------------------- | ----------- |
| `XMLCALABASH_CONFIG` | (**New in v4.0**) XML Calabash 3 configuration file used when testing XProc. Note: The configuration file cannot contain any Saxon options - specify these using the `SAXON_CUSTOM_OPTIONS` environment variable. |
| `SCHXSLT2_TRANSPILER`[²](#Footnotes) | (**New in v4.0**) Location of the SchXslt2 `transpile.xsl` stylesheet to use instead of the one packaged with XSpec. |

_**NEW**_: updated with link to footnote 2, plus this needs some words about the 3 environment variables now that SchXslt2 is the default

| Environment Variable | Description |
| -------------------- | ----------- |
| `SCHEMATRON_XSLT_INCLUDE`[²](#Footnotes) | **(Deprecated as of v4.0)** File path of an XSLT for the 1st step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `SCHEMATRON_XSLT_EXPAND`[²](#Footnotes) | **(Deprecated as of v4.0)** File path of an XSLT for the 2nd step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |
| `SCHEMATRON_XSLT_COMPILE`[²](#Footnotes) | **(Deprecated as of v4.0)** File path of an XSLT for the 3rd step of compiling a Schematron schema with SchXslt. Use this property only if you want to use SchXslt instead of SchXslt2. |

_**NEW**_: footnote

## Footnotes
2. `SCHXSLT2_TRANSPILER` cannot be used when `SCHEMATRON_XSLT_*` are set, and vice versa.