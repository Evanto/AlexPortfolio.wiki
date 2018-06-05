 ## 1. Introduction

### 1.1 Variables

#### const
constant (not rewritable) variables. You assign them a value once and can't reassign it.
#### let
rewritable variable
#### var

The difference between `let` and `var` is in scoping. `var` is scoped to the nearest function block and `let` is scoped to the nearest enclosing block, which can be smaller than a function block. Both are global if outside any block.

Also, variables declared with `let` are not accessible before they are declared in their enclosing block. As seen in the demo, this will throw a ReferenceError exception.


`console.log("Hello!");`  

Functions 

// function declaration
function isEven(num) {  
  return num % 2 === 0;
}
