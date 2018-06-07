 ## 1. Introduction & Functions

### 1.1 Variables
[Difference between using “let” and “var” (SO)](https://stackoverflow.com/questions/762011/whats-the-difference-between-using-let-and-var-to-declare-a-variable-in-jav)          
[var, let, or const? (Medium)](https://medium.com/javascript-scene/javascript-es6-var-let-or-const-ba58b8dcde75)  
[let vs var (Medium)](https://codeburst.io/difference-between-let-and-var-in-javascript-537410b2d707)  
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

#### var, let or const
[var, let, or const? (Medium)](https://medium.com/javascript-scene/javascript-es6-var-let-or-const-ba58b8dcde75)       
- KISS: a single identifier should only be used to represent a single concept.     
- If I don’t need to reassign, `const` is my default choice over `let` because I want the usage to be as clear as possible in the code.     
- I use `let` when I need to reassign a variable. Because I use one variable to represent one thing, the use case for `let` tends to be for loops or math algorithms.     
- I don’t use `var` in ES6. There is value in block scope for loops, but I can’t think of a situation where I’d prefer `var` over `let`.     
- `const` is a signal that the identifier won’t be reassigned.     
- `let`, is a signal that the variable may be reassigned, such as a counter in a loop, or a value swap in an algorithm. It also signals that the variable will be used only in the block it’s defined in, which is not always the entire containing function.    
- `var` is now the weakest signal available when you define a variable in JavaScript. The variable may or may not be reassigned, and the variable may or may not be used for an entire function, or just for the purpose of a block or loop.     

### 1.2 Functions   
[6 ways to declare JavaScript functions](https://dmitripavlutin.com/6-ways-to-declare-javascript-functions/)        
JS Function types:
- Function Declaration
- Function Expression
- Arrow Function
- Arrow function concise body
- 

#### Function declaration 
Always starts with the word `function`
No `;`!
```
function myAge() = {
}
```

#### Function expression
```
const myAge() = function {
};
```
#### Arrow function
```
const myAge = () => {
};
```
#### Arrow 
```
const myAge = arg1 => 98 * 81;
```

#### Function Declaration vs Function Expression
[Function Declaration vs Function Expression (SO)](https://stackoverflow.com/questions/1013385/what-is-the-difference-between-a-function-expression-vs-declaration-in-javascrip)     
[Function expressions vs. function declarations (gomakethings.com)](https://gomakethings.com/function-expressions-vs-function-declarations/)      
- Function declarations load before any code is executed.
- Function expressions load only when the interpreter reaches that line of code.

If you try to call an FE before it's loaded, you'll get an error. If you call an FD instead, it always works, because no code can be called until all declarations are loaded.

#### When use FD and when FE?
Chris Ferdinandi's take:
[Function expressions vs. function declarations (gomakethings.com)](https://gomakethings.com/function-expressions-vs-function-declarations/)      
- It's a matter of personal preference
- The more important thing is to pick 1 style of writing functions and stick with it throughout your code
- If you need to call a function before it’s declared, then, of course, use FD 
- I personally prefer FEs, and use them extensively in all of my code. I like them for one reason: they force more structure into the code base.
- With FEs, I cannot call a function before I’ve expressed it, so my code has a nice, neat structure. Functions that call other functions are written in a specific order every time, because they won’t work otherwise. And any code I run to kick things off happens at the end of the file. 

### 1.3 Arrays
[JavaScript array push, pop, shift, unshift: how to remember the difference (dev.to)](https://dev.to/yaphi1/javascript-array-push-pop-shift-unshift-how-to-remember-the-difference)     
(https://simplestepscode.com/array-push-pop-shift-unshift/)     
[How can I add new array elements at the beginning of an array in JavaScript?
(SO)](https://stackoverflow.com/questions/8073673/how-can-i-add-new-array-elements-at-the-beginning-of-an-array-in-javascript)     
[JavaScript array push, pop, shift, unshift: how to remember the difference (simplestepscode.com)](https://simplestepscode.com/array-push-pop-shift-unshift/)           
#### Push, Pop, Shift, Unshift     
These 4 methods are from addig/removing items fro the end/beginning of an array.     
How to remember:     
"P" words - work with the end of array     
"shift" words - work with the beginnig (they shift an array since they add/remove items at the beginning)     
Long words add (Unshift, Push)     
Short words remove (Shift, Pop)     
   




