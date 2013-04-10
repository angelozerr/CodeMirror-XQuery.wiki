CodeMirror [addon/hint/show-hint.js](https://github.com/marijnh/CodeMirror/blob/master/addon/hint/show-hint.js) which manages completion provides 2 observable callbacks : 

 * **onSelect** : which is called when completion item is selected.
 * **onClose** : which is called when completion popup is closed.

CodeMirror-XQuery provides [addon/hint/show-context-info.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-xquery/addon/hint/show-context-info.js) which uses those 2 callbacks to display in a popup contextual infopops information (description about the function,etc) that is related to the selected completion item. 