This page contains examples that may be used in order to test Bookmarklets.js. These examples will not be able to run without running Bookmarklets.js before it.
# bookmarklets.workspaces.compileJavaScript
## bookmarklets.workspaces.compileJavaScript.assemble()
```javascript
bookmarklets.workspaces.compileJavaScript.assemble(bookmarklets.tools.CSVParser("https://www.google.com,https://www.bing.com,https://www.yahoo.com,https://www.twitter.com,https://www.facebook.com,https://www.youtube.com,https://www.wikipedia.org"));
```
## bookmarklets.workspaces.compileJavaScript.assembleAndExecute()
```javascript
bookmarklets.workspaces.compileJavaScript.assembleAndExecute(bookmarklets.tools.CSVParser("google.com,bing.com,yahoo.com,twitter.com,facebook.com,youtube.com,wikipedia.org"));
```