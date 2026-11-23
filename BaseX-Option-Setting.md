BaseX Option Setting


|     | Ant | xspec.sh, xspec.bat | XML Calabash |
| --- | --- | ------------------- | ------------ |
|Command-line option(s)	| basex.custom.options Ant property | BASEX_CUSTOM_OPTIONS environment variable | N/A |
|Global option(s)       | `.basex` configuration file, or  <br />basex.jvm Ant property using the System Property format | `.basex` configuration file, or <br />BASEX_JVM environment variable using the System Property format | `.basex` configuration file, or <br /> the System Property format when calling XML Calabash |
| Non-global option(s)  | `.basex` configuration file, or <br />basex.custom.options using the Set option format | `.basex` configuration file,  or<br /> BASEX_CUSTOM_OPTIONS using the Set option format, or <br />BASEX_JVM | `.basex` configuration file, or <br />the System Property format when calling XML Calabash |


Table the other way round:
|                     | Command-line option(s) | Global option(s) | Non-global option(s) |
| ------------------- | ---------------------- | ---------------- | -------------------- |
| Ant                 | basex.custom.options property  | `.basex` configuration file, or  <br />basex.jvm property using the System Property format | `.basex` configuration file, or <br />basex.custom.options using the Set option format |
| xspec.sh, xspec.bat | BASEX_CUSTOM_OPTIONS environment variable | `.basex` configuration file, or <br />BASEX_JVM environment variable using the System Property format | `.basex` configuration file,  or<br /> BASEX_CUSTOM_OPTIONS using the Set option format, or <br />BASEX_JVM using the System Property format |
| XML Calabash        | N/A | `.basex` configuration file, or <br /> the System Property format when calling XML Calabash | `.basex` configuration file, or <br />the System Property format when calling XML Calabash |






Set option format - `-Ooptionname=optionvalue` e.g. `-OTRUSTEXTERNAL=true`  
System property format - `-Dorg.basex.optionname=optionvalue` e.g. `-Dorg.basex.TRUSTEXTERNAL=true` (documented in [Start Scripts](https://docs.basex.org/main/Start_Scripts))
