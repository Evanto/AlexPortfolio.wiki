 ## 1. Introduction

### 1.1 Variables
[Difference between using “let” and “var” (SO)](https://stackoverflow.com/questions/762011/whats-the-difference-between-using-let-and-var-to-declare-a-variable-in-jav)          
[var, let, or const? (Medium)](https://medium.com/javascript-scene/javascript-es6-var-let-or-const-ba58b8dcde75)    
#### const
Constant (non-rewritable) variables. You assign them once and can't reassign.
#### let, var
Rewritable variables with differences in scope/behaviour in cases of Block, Redeclaration, Global.    
#### var:     
- available anywhere in a function, even if declared in a block inside it
- as a global variable, can be used as a property on a global object
- under strict mode, can be reassigned in the same scope

#### let:     
- available only in the block where it declared, not available in its function
- can't be used as a property on a global object
- under strict mode, can't be reassigned     
 
- Block:       
If you have a function with a block inside (ex.: loop):  
- `var` is visible anywhere in the function    
- `let` is visible only inside the block (loop)   
```
function allyIlliterate() {
    //tuce is NOT visible here

    for( let tuce = 0; tuce < 5; tuce++ ) {
        //tuce is only VISIBLE here (and in the for() parentheses)
        //and there is a separate tuce variable for each iteration of the loop
    }

    //tuce is NOT visible here
}

function byE40() {
    //nish is VISIBLE here

    for( var nish = 0; nish < 5; nish++ ) {
        //nish is VISIBLE to the whole function
    }

    //nish is VISIBLE here
}
```
- Redeclaration      
Under strict mode, `var` lets you re-declare the same variable in the same scope. `let` won't:  
[Strict Mode (Mozilla)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)   
```
'use strict';
var me = 'foo';
var me = 'bar'; // now `me` equals `bar`
```
```
'use strict';
let me = 'foo';
let me = 'bar'; // SyntaxError: Identifier 'me' has already been declared
```
- Global     
As global variables, `var` and `let` are scoped similarly (globally).    
Yet `var` global variables can be used as properties on a global `window` object, but `let` can't:    
```
var i = 'able'; // globally scoped
let me = 'go';  // globally scoped

console.log(window.i); // 'able'
console.log(window.me); // undefined
```
`var` is scoped to the nearest function block, `let` is scoped to the nearest enclosing block, which can be smaller than a function block. Both are global if outside any block.

Also, variables declared with `let` are not accessible before they are declared in their enclosing block. This will throw a ReferenceError exception.

### 1.2 Functions       

// function declaration
function isEven(num) {  
  return num % 2 === 0;
}
