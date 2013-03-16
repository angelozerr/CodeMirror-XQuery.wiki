CodeMirror-XQuery supports completion for XQuery with several context :

# Completion with variables 

Completion works with global (declare variable) and local (let) variables :

![Completion Variable Let](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionVariableLet.png)

Completion works with parameters function: 

![Completion Function Params](https://github.com/angelozerr/CodeMirror-XQuery/wiki/images/CompletionFunctionParams.png)

# Completion with declared functions

b) completion with declared function (local functions).

declare function ns:f($a as xs:string, $b as xs:int) {
}

(here Ctrl+Space displays ns:f($a as xs:string, $b as xs:int))
c) completion with imported modules

import module namespace user = "http://marklogic.com/plugins/security/user" at "../models/user-model.xqy";

(here Ctrl+Space displays user - http://marklogic.com/plugins/security/user)
d) completion with default modules

In XQuery you can have default module (like fn:*) an dyou not need to import it. For instance in the Marklogic you have default xdmp map modules.
So if you do Ctrl+Space, it displays xdmp, and map

To manage that, you register the module with a prefix (and functions) like this :

CodeMirror.defineXQueryModule({"prefix":"xdmp","namespace":"http://marklogic.com/xdmp","functions":[...
If you don't declare prefix, you must to use import module to use it.

e) completion with functions of imported/default modules

if you do xdmp:, the completion displays the function of the module.

f) completion with namespace.

if you do (not in this demo) Ctrl+Space after import module namespace user = "
it displays list of namespace which comes from modules registered CodeMirror.defineXQueryModule (without prefix).