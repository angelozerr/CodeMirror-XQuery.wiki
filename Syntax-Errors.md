# Syntax Errors

## Features

CodeMirror provides the [lint feature](http://codemirror.net/demo/lint.html) to display syntax errors. CodeMirror-XQuery uses this feature to implement a remoting lint (the XQuery is validated on server side which is called with an Ajax request (jQuery)).

When errors occurs, they appear like this : 

![SyntaxError1](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/SyntaxError1.png)

To know the detail of the error, go on the error gutter and tooltip appears with the error message : 

![SyntaxError2](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/SyntaxError2.png)

CodeMirror-XQuery hosts the statusline addon to display the number of errors. If you click on this status, it select the code where there is the first error : 

![SyntaxError3](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/SyntaxError3.png)

When there are none errors, status displays a green icon : 

![SyntaxError4](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/SyntaxError4.png)

## How it works?

Because it exists a lot of XQuery processor which implements XQuery by adding some build-in, the syntax errors must to do on server side with the well XQuery processor implmentation.

For instance, the demo uses Saxon to compile the XQuery content comming from the editor and returns a JSON array with the errors. Each time you type content in the editor, an Ajax request is created (with timeout) to collect from the server side the errors.

So the XML Databases ([MarkLogic](http://www.marklogic.com/), [Zorba](http://www.zorba-xquery.com/), etc) which wish to implement the syntax errors, must create a service which parse an xquery and returns a JSON array with the errors.