# Glossary

## ToC

* [Node](#node)
* [Subject](#subject)
* [Object](#object)
* [Corpus](#corpus)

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

## Corpus

This project uses corpus files as a form of documentation and testing. Usually these files will live next to their counterpart source files under a [corpus directory](https://github.com/sansarip/owlbear/tree/main/src/cljs/owlbear/ts/edit/corpus/slurp). 

The structure of the corpus files is as follows:

* H1 headers denote the function under test e.g. 
```markdown
# TypeScript Forward Slurp
```
* H2 headers descriptions for groups of tests (test blocks) e.g.
```markdown
# TypeScript Forward Slurp
## Empty Array
```
* Code block pairs denote the input and expected outputs. The first code block in the pair is the input source, and the second code block is the expected output source with the function applied e.g. 
<img src="https://i.gyazo.com/7c768e1a3eb8bb6d04b5c65fa513dde7.png" width="800px"/>

* Multiple code block pairs may be under one H2
