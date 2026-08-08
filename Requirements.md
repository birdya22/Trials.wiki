__**GENERAL NOTES**__: may be more updates required


__**NOTES**__: add MorganaXProc-IIIee (needs more work), turn 'No' into 'Yes' for BaseX / CLI and Ant and SchXslt2 / XML Calabash 3

# General
Testing with XSpec has 3 parts, which are:
- the type of code to be tested (XSLT, XQuery, Schematron, XProc)
- the processor used to execute the test code (Saxon, BaseX, SchXslt2, XQS, XML Calabash 3, MorganaXProc-IIIee)
- the tool used to launch the test (Command scripts `xspec.bat`/`xspec.sh`, Ant, XML Calabash3, MorganaXProc-IIIee) 

The allowed combinations are shown in the following table:

| Test       | Processor          | Cmd Script | Ant | XML Calabash 3 | MorganaXProc-IIIee |
| -----      | ----               | ---------- | --- | ---------------| ------------------ |
| XSLT       | Saxon              | Yes        | Yes | Yes            | No                 |
| XQuery     | Saxon              | Yes        | Yes | Yes            | No                 |
| XQuery     | BaseX              | Yes        | Yes | Yes            | No                 |
| Schematron | SchXslt2           | Yes        | Yes | Yes            | No                 |
| Schematron | XQS                | Yes        | Yes | Yes            | No                 |
| XProc      | XML Calabash3      | Yes        | Yes | Yes            | No                 |
| XProc      | MorganaXProc-IIIee | No         | No  | No             | Yes                |

__**NOTES**__: Add new section on MorganaXProc-IIIee
# Common Requirements
## MorganaXProc-IIIee
xxx

__**NOTES**__: Add new bullet for MorganaXProc-IIIee - is there a link?
# XSpec internal testing
- [MorganaXProc-IIIee](link???) latest or near-latest released version

