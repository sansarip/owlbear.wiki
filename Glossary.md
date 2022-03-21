# Glossary

## Subject <a name="subject"></a>

A subject is a node that is capable of performing an action on other nodes. For example, HTML elements are subject nodes that can slurp/barf/raise other nodes. Most subject nodes are also [object](#object) nodes.

### HTML subject nodes
* comments
* non-self-closing elements

### TS subject nodes
* arrays
* JSX elements
* JSX expressions i.e. `{}` in JSX
* objects
* statement blocks e.g. function, interface, type bodies
* strings

## Object <a name="object"></a>

An object is a node that can be acted on. For example, HTML text nodes are object nodes that can be slurped/burfed/raised, but they cannot slurp/barf/raise other nodes. Not all nodes are object nodes.

### HTML object nodes
* comments
* CDATA
* doctype declarations
* elements
* non-empty texts
* scripts
* styles

### TS object nodes
* all expressions
* function declarations
* labeled statements
* statement blocks
* variable declarations




