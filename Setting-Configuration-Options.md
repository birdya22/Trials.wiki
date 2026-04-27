## Setting Configuration Options
When testing XProc, configuration options are specified differently depending on how tests are run.

## Running with `xspec.bat` or `xspec.sh`

### Setting Saxon options
This is done the same way as for other testing scenarios by specifying the options in the `SAXON_CUSTOM_OPTIONS` environment variable.
 
### Setting XML Calabash 3 options
This is done by specifying the name of the XML Calabash 3 configuration file in the `XMLCALABASH_CONFIG` environment variable.

**NOTE:** You cannot specify Saxon options in the XML Calabash 3 configuration file.

## Running with Ant

### Setting Saxon options
This is done the same way as for other testing scenarios by specifying the options in the `saxon.custom.options` property.

### Setting XML Calabash 3 options
This is done by specifying the absolute URI of the XML Calabash 3 configuration file in the `xspec.xmlcalabash.config` property. The value must be an absolute URI, using forward slashes '/' e.g. `file:///C:/xmlcalabash/xmlcalabash3.xml`.

**NOTE:** You cannot specify Saxon options in the XML calabash 3 configuration file.

## Running with XML Calabash 3

### Setting Saxon and XML Calabash 3 options
This is done by specifying the options in the XML Calabash 3 configuration file. See the [XML Calabash 3 User Guide](https://docs.xmlcalabash.com/userguide/current/running.html#cli-configuration) for details.

