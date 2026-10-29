# Investigation of test `catalog-01_query.xspec` and BaseX 12.4 inability to resolve `@query-at` with a catalog

Looking at the compiled query, the `@query-at` is converted into `import module "x-urn:test:catalog-01" at "catalog-01:/tested.xqm";`.
The XQuery specs (3.1 and 4.0) says that both of the strings are `URILiteral`s, the first one being the target namespace and the one after `at` being a location hint.

The BaseX documentation says the following about catalogs and module imports:
> If enabled, a catalog is universally applied for resolving: URIs (for module imports);
 
I created a very simple test case using the helper module, which defines a variable and tried various changes using both Saxon and BaseX to see what happened.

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
2. `catalog-a` - I wondered if there was some confusion with the namespace value as that contains `catalog-01:`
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

I ran the 3 options for `xxx` with Saxon 12.10/13.1 and BaseX 12.4/13 and the results are in the table below.
| Test             | `catalog-01:`                       | `catalog-a`                        | `catalog-a:` |
| ----             | ----                                | ----                               | ----         |
| Saxon 12.10      | Works                               | cannot find `catalog-a\helper.xqm` | Works        |
| Saxon 13.1       | Works                               | unknown protocol: x-urn            | Works        |
| BaseX 12.4       | Invalid URI: catalog-01:/helper.xqm | Works                              | Works        |
| BaseX 13 preview | Invalid URI: catalog-01:/helper.xqm | Works                              | Works        |

For BaseX I ran the tests twice, with and without `XML resolver jar 6.1.0` on the classpath. The results were the same.


 