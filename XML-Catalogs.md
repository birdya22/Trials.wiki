# XML Catalogs Investigation between Saxon and BaseX

I created a cut down version of the XQuery catalog test to see what happens in different scenarios. The `catalogs\catalog-01_query.xspec` test runs with Saxon but fails with BaseX 12.4.

The basic test is below where I have different values for `xxx`:
```
xquery version "3.1";
import module "x-urn:test:catalog-01:helper" at "xxx/helper.xqm";
declare namespace catalog-01-helper = "x-urn:test:catalog-01:helper";

$catalog-01-helper:globalvar
```

The `helper.xqm` is the same as the one in XSpec:
```
module namespace catalog-01-helper = "x-urn:test:catalog-01:helper";

declare variable $catalog-01-helper:globalvar as xs:string := 'global-variable-value';
```

The values for `xxx` are:
1. `catalog-01:` - the same as in XSpec
2. `catalog-a` - I wondered if there was some confusion with the namespace value `x-urn:test:catalog-01:helper`
3. `catalog-a:` - I wondered if the `:` caused problems

The XML catalog is:
```
<?xml version="1.0" encoding="UTF-8"?>
<catalog xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog">
	<rewriteURI rewritePrefix="./" uriStartString="catalog-a/" />
	<rewriteURI rewritePrefix="./" uriStartString="catalog-a:/" />
	<rewriteURI rewritePrefix="./" uriStartString="catalog-01:/" />
</catalog>
```

I ran the 3 options for `xxx` with Saxon and BaseX (4 times and the results are in the table below.
| Test             | `catalog-01:` | `catalog-a` | `catalog-a:` |
| ----             | ----          | ----        | ----         |
| Saxon 12.10      | Works         | cannot find `catalog-a\helper.xqm` | Works |
| Saxon 13.1       | Works         | unknown protocol: x-urn | Works |
| BaseX 12.4       | Invalid URI: catalog-01:/helper.xqm | Works | Works |
| BaseX 13 preview | Invalid URI: catalog-01:/helper.xqm | Works | Works |

For BaseX I ran the tests twice, with and without `XML resolver jar 6.1.0` on the classpath. The results were the same.


 