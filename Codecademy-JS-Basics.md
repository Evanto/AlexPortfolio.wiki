 ## 1. Introduction

### 1.1 Variables

#### const
constant (not rewritable) variables. You assign them a value once and can't reassign it.
#### let, var
Rewritable variables with differences in scope in cases of Block, Redeclaration, Global.    
Block    
If you have a function with a block inside (ex.: loop):
- `var` is visible anywhere in the function    
- `let` is visible only inside the block (loop)   

```
function allyIlliterate() {
    //tuce is *not* visible out here

    for( let tuce = 0; tuce < 5; tuce++ ) {
        //tuce is only visible in here (and in the for() parentheses)
        //and there is a separate tuce variable for each iteration of the loop
    }

    //tuce is *not* visible out here
}

function byE40() {
    //nish *is* visible out here

    for( var nish = 0; nish < 5; nish++ ) {
        //nish is visible to the whole function
    }

    //nish *is* visible out here
}
```
They are similar in: 
- global scope
- Functions


`var` is scoped to the nearest function block and `let` is scoped to the nearest enclosing block, which can be smaller than a function block. Both are global if outside any block.

Also, variables declared with `let` are not accessible before they are declared in their enclosing block. As seen in the demo, this will throw a ReferenceError exception.


`console.log("Hello!");`  

Functions 

// function declaration
function isEven(num) {  
  return num % 2 === 0;
}
