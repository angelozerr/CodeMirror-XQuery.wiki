CodeMirror XQuery provides the [addon/hint/templates-hint.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-extension/addon/hint/templates-hint.js) which gives you the capability to define completion template (like Eclipse) which works with any mode (xquery, javascript, etc).

# XQuery Template Completion Sample

The [addon/hint/xquery-templates.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-xquery/addon/hint/xquery-templates.js) addon provides some usefull XQuery templates. In this sample we wish generates quickly a flowr snippet with the following template : 

	{
		"name" : "flowr",
		"description" : "Insert a simple FLWOR Expression",
		"template" : "for $$${iteration_variable} in expression\nlet $$${variable} := expression\nreturn $$${iteration_variable}${cursor}"
	}

You can play with the [XQuery demo](http://demo-angelozerr.rhcloud.com/CodeMirror-Java/xquery.html) to test this feature. Type **flo** in the editor and **Ctrl+Space** to open the completion:

![Completion Template XQuery 1](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery1.png)

After selecting the flowr template, the following code snippet is inserted in the editor : 

![Completion Template XQuery 2](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery2.png)

The first variable *iteration_variable* is selected. If you modify it, it modifies the other *iteration_variable* variables: 

![Completion Template XQuery 3](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery3.png)

If you key **Tab**, you select the next variable to replace (here variable) : 

![Completion Template XQuery 4](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery4.png)

To quit the template mode, use **Esc** or type any code in the editor : 

![Completion Template XQuery 5](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateXQuery5.png)

# Javascript Template Completion Sample

The [codemirror-javascript/addon/hint/javascript/javascript-templates.js](https://github.com/angelozerr/CodeMirror-XQuery/blob/master/codemirror-javascript/addon/hint/javascript/javascript-templates.js) addon provides some usefull Javascript templates. In this sample we wish generates quickly a for snippet with the following template : 

	{
		"name" : "for",
		"description" : "iterate over array with temporary variable",
		"template" : "for (var ${index} = 0; ${index} < ${array}.length; ${index}++) {\nvar ${array_element} = ${array}[${index}];\n${cursor}\n}"
	}

You can play with the [Javascript demo](http://demo-angelozerr.rhcloud.com/CodeMirror-Java/codemirror-javascript/demo/javascript-all.html) to test this feature. 

Type **for** in the editor and **Ctrl+Space** to open the completion:

![Completion Template Javascript 1](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS1.png)

After selecting the for template, the following code snippet is inserted in the editor :

![Completion Template Javascript 2](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS2.png)

The first variable *index* is selected. If you modify it, it modifies the other *index* variables :

![Completion Template Javascript 3](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS3.png)

If you key **Tab**, you select the next variable to replace (here array) that you can replace it too :

![Completion Template Javascript 4](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS4.png)

To quit the template mode, use **Esc** or type any code in the editor :

![Completion Template Javascript 5](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionTemplateJS5.png)