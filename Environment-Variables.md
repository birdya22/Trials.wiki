...

_**NEW**_: add

| Environment Variable | Description |
| -------------------- | ----------- |
| `XMLCALABASH_CONFIG` | (**New in v4.0**) XML Calabash 3 configuration file used when testing XProc. Note: The configuration file cannot contain any Saxon options - specify these using the `SAXON_CUSTOM_OPTIONS` environment variable. |
| `SCHXSLT2_TRANSPILER`[²](#Footnotes) | (**New in v4.0**) Location of the SchXslt2 `transpile.xsl` stylesheet to use instead of the one packaged with XSpec. |

_**NEW**_: updated with link to footnote 2, plus this needs some words about the 3 environment variables now that SchXslt2 is the default

| Environment Variable | Description |
| -------------------- | ----------- |
| `SCHEMATRON_XSLT_INCLUDE`[²](#Footnotes) | TBS |
| `SCHEMATRON_XSLT_EXPAND`[²](#Footnotes) | TBS |
| `SCHEMATRON_XSLT_COMPILE`[²](#Footnotes) | TBS |

_**NEW**_: footnote

## Footnotes
2. `SCHXSLT2_TRANSPILER` cannot be used when `SCHEMATRON_XSLT_*` are set, and vice versa.