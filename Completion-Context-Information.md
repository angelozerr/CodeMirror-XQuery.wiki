CodeMirror [addon/hint/show-hint.js](https://github.com/marijnh/CodeMirror/blob/master/addon/hint/show-hint.js) which manages completion provides 2 observable callbacks : 

 * **onSelect** : which is called when completion item is selected.
 * **onClose** : which is called when completion popup is closed.

CodeMirror-XQuery provides [addon/hint/show-context-info.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-xquery/addon/hint/show-context-info.js) which uses those 2 callbacks to display in a popup contextual infopops information (description about the function,etc) that is related to the selected completion item.

Here a screenshot about description of XQuery function : 

![Completion Context Info XQuery](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionContextInfoXQuery.png)

and XQuery template : 

![Completion Context Info XQuery Template](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionContextInfoXQueryTemplate.png)

You can play with the [XQuery online demo](http://demo-angelozerr.rhcloud.com/CodeMirror-Java//xquery.html) to see this feature in action.

Here a screenshot about description of HTML element : 

![Completion Context Info HTML](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionContextInfoHTML.png)

You can play with the [HTML online demo](http://demo-angelozerr.rhcloud.com/CodeMirror-Java/codemirror-xquery/demo/html5complete.html) to see this feature in action.