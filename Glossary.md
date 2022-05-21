# Glossary

## Node
Nodes are parsed groupings of data. To give an example, the following HTML `<div></div>` may be parsed as `(element (start_tag) (end_tag))`. Each one of those pairs of parens represents a node. Tree-sitter produces a tree of nodes when it parses data. Tree-sitter nodes contain additional helpful information like access to start/end indices, prev/next siblings, a list of immediate child nodes, etc.

## Subject

A subject is a node that is capable of performing an action on other nodes. For example, HTML elements are subject nodes that can slurp/barf/raise other nodes. Most subject nodes are also [object](#object) nodes.

The below examples are not necessarily _all_ of the different kinds of subject nodes!

### HTML subject nodes
* comments
* non-self-closing elements

### TS subject nodes
* arrays
* JSX elements/fragments
* JSX expressions e.g. `{}` in JSX
* JSX arguments e.g. the `()` in `foo()`
* JS objects
* parenthesized expressions
* statement blocks e.g. function, interface, type bodies
* strings
* template string substitutions e.g. `${}`

## Object

An object is a node that can be acted on. For example, HTML text nodes are object nodes that can be slurped/burfed/raised, but they cannot slurp/barf/raise other nodes. Not all nodes are object nodes.

The below examples are not necessarily _all_ of the different kinds of object nodes -there are lots!

### HTML object nodes
* comments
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