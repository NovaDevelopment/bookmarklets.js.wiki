# Summary
## Supported Versions
1.0.0+
## Purpose
Compiles JavaScript code from a string of URLs in comma separated values (CSV) format
## Access Method
```javascript
bookmarklets.workspaces.compileJavaScript.assemble(URLArray)
```
## Other Information
*No content*
# Details
## Return Value
### Description
JavaScript code that opens the URLs listed in CSV format from the `CSV` parameter
### Type
String
## Parameters
### `URLArray`
#### Description
The array of URLs, including `"http://"` and `"https://"` to be compiled into JavaScript code
#### Type
`Object`, required