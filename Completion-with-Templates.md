CodeMirror XQuery provides the [addon/hint/templates-hint.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-xquery/addon/hint/templates-hint.js) which gives you the capability to define completion template (like Eclipse) which works with any mode (xquery, javascript, etc).

# XQuery Template Completion Sample

The [addon/hint/xquery/xquery-templates.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-xquery/addon/hint/xquery/xquery-templates.js) addon provides some usefull XQuery templates. In this sample we wish generates quickly a flowr snippet with the following template : 

  {
    "name" : "flowr",
    "description" : "Insert a simple FLWOR Expression",
    "template" : "for $$${iteration_variable} in expression\nlet $$${variable} := expression\nreturn $$${iteration_variable}${cursor}"
  }

Type **flo** in the editor and *Ctrl+Space* to open the completion:

![Completion Template XQuery 1](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery1.png)

![Completion Template XQuery 2](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery2.png)

![Completion Template XQuery 3](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery3.png)

![Completion Template XQuery 4](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery4.png)

![Completion Template XQuery 5](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery5.png)

# Javascript Template Completion Sample

![Completion Template Javascript 1](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS1.png)

![Completion Template Javascript 2](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS2.png)

![Completion Template Javascript 3](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS3.png)

![Completion Template Javascript 4](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS4.png)

![Completion Template Javascript 5](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS5.png)