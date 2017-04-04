# A Guide to Spacing and Indentation
For most new programmers (and even some vets out there), spacing and indentation may not seem like a very important aspect of coding, especially when we're really focused on our logic. But for anyone who's worked on group projects and large codebases, we've found that following certain standards for our whitespacing is near as valuable as the code itself.

For those who've never worked in a group, this may seem a truly trivial thing. You're comfortable with the way you space your code, and you know how to navigate it. So what's the problem?

The problem comes in when you start working in other codebases, or working with teams in general, and suddenly you're struggling to find parts of their code because you're not used to their spacing habits, or they're using shoddy indentation. And the same is true for other people reading your code.

Over time, we've developed certain standards for our spacing and indentation in JavaScript, a standard that has been strongly enforced by the [airbnb linting rules](https://github.com/airbnb/javascript#whitespace). In this blog post, I'm going to write a collection of examples for how you should be spacing and indenting your code. I would highly suggest for those out there who are not yet following these standards to start adopting them. Job seekers will find potential employers viewing your code as amateur or novice, and teammates will struggle to find the parts they need in your code. And most of all, it will help *you* understand your code better.

This is mostly just an excerpt of extra examples based on the [airbnb documentation](https://github.com/airbnb/javascript#whitespace) on whitespacing, and follows all guidelines given there.

-----
## Table of Contents
- [Indentation](#indetation)
- [New Lines](#new-lines)
- [If - Else If - Else](#if---else-if---else)
- [Loops](#loops)
- [Operators](#operators)
- [Variable Declaration](#variable-declaration)
- [Functions](#functions)

-----
## Indentation
Probably the biggest issue out there, it's *very* important to have good indentation in your code. AirBnb's rules suggest using two spaces, and ensuring tab translation (ie, your editor is set to turn your tabs into spaces), but honestly, the most important thing is keeping your code consistent. Sublime Text 3 is set to 4 spaces as a default, so some may be more familiar with this.

I'll be referring to indentation by the 2 spaces rule, but keep in mind that you could replace this with 4 spaces if you'd prefer.

Each block of code should be indented by 2 more spaces than its parent, a block of code being defined as any code within a function declaration, if/else-if/else block, for/for-in/while loops, switch statements, etc. The end a code block should be even with the start of said code block. For example:

#### Simple Example
```javascript
var test = function(testPhrase) {  // 0 spaces - start of test function 
  console.log(testPhrase);         // 2 spaces - < test function
}                                  // 0 spaces - end of test function
```
#### Simple Nested Example
```javascript
var test = function(logOrAlert, testPhrase) {  // 0 spaces - start of test function
  if (logOrAlert === 'console') {              // 2 spaces - start of if statement < test function
    console.log(testPhrase);                   // 4 spaces - < if statement < test function
  } else if (logOrAlert === 'alert') {         // 2 spaces - end of if statement/start of else statement < test function
    alert(testPhrase);                         // 4 spaces - < else if statement < test function
  }                                            // 2 spaces - end of else if < test function 
}                                              // 0 spaces - end of test function
```
#### Complex Example
```javascript
var test = function(alertType, testPhrase) {                  // 0 spaces - start of test function 
  var alertFunctions = {                                      // 2 spaces - start of alertFunctions object < test function 
    alert: function(phrase) {                                 // 4 spaces - start of alert function < alertFunctions object < test function 
      alert(phrase);                                          // 6 spaces - < alert function < alertFunctions object < test function 
    },                                                        // 4 spaces - end of alert function < alertFunctions object < test function 
    confirm: function(phrase) {                               // 4 spaces - start of confirm function < alertFunctions object < test function 
      return confirm(phrase);                                 // 6 spaces - < confirm function < alertFunctions object < test function 
    },                                                        // 4 spaces - end of confirm function < alertFunctions object < test function 
    prompt: function(phrase); {                               // 4 spaces - start of prompt function < alertFunctions object < test function 
      return prompt(phrase);                                  // 6 spaces - < prompt function < alertFunctions object < test function 
    },                                                        // 4 spaces - end of prompt function < alertFunctions object < test function 
    log: function(phrase) {                                   // 4 spaces - start of log function < alertFunctions object < test function 
      console.log(phrase);                                    // 6 spaces - < log function < alertFunctions object < test function 
    },                                                        // 4 spaces - end of log function < alertFunctions object < test function 
    default: function(phrase) {                               // 4 spaces - start of default function < alertFunctions object < test function 
      throw new Error('Unrecognized alert type "' + phrase    // 6 spaces - < default function < alertFunctions object < test function 
        + '". Please use on of the following: '               // 8 spaces - continuation of line 16 (above) < default function < alertFunctions object < test function 
        + '"alert", "confirm", "prompt", or "log"');          // 8 spaces - continuation of line 16 < default function < alertFunctions object < test function 
    }                                                         // 4 spaces - end of default function < alertFunctions object < test function 
  }                                                           // 2 spaces - end of alertFunctions object < test function 

  if (!alertFunctions[alertType]) {                           // 2 spaces - start of if statement < test function 
    alertFunctions.default(alertType);                        // 4 spaces - < if statement < test function 
  } else {                                                    // 2 spaces - end of if statement/start of else statement < test function 
    return alertFunctions[alertType](testPhrase);             // 4 spaces - < else statement < test function 
  }                                                           // 2 spaces - end of else statement < test function 
}                                                             // 0 spaces - end of test function 
```

-----
## New Lines
**1.** All files should end with a new line. The last line of any JavaScript file should not contain code.

**2.** Avoid excessive use of new lines. You can use a single new line to separate blocks of logic, but do not use more than necessary, and try to keep your code as symmetrical as possible.

#### Bad
```javascript
function test(testPhrase) {
  var rabbit = 'bunny';

  var dog = 'doggy';



  if (testPhrase === rabbit) {

    console.log('oh, it\'s a wee rabbit!');
  } else {
    console.log('awwww, it\'s a ' + dog);


  }

  
}
```
#### Good 
```javascript
function test(testPhrase) {
  var rabbit = 'bunny';
  var dog = 'doggy';

  if (testPhrase === rabbit) {
    console.log('oh, it\'s a wee rabbit!');
  } else {
    console.log('awwww, it\'s a ' + dog);
  }
}
```

-----
## If - Else If - Else
**1.** Else if and else statements should begin on the same line as the previous if or else if ended.
#### Bad
```javascript
if (truth) {
  return true;
}
else if (!truth) {
  return false;
}
else {
  throw new Error('What is going on??');
}
```
#### Also Bad
```javascript 
if (truth) 
{
  return true;
}
else if (!truth) 
{
  return false;
}
else 
{
  throw new Error('What is going on??');
}
```
#### Good!
```javascript
if (truth) {
  return true;
} else if (!truth) {
  return false;
} else {
  throw new Error('What is going on??');
}
```

**2.** There should be a space to the right of the keyword(ie, if - else if - else), and before and after the curly braces.
#### Bad
```javascript
if(truth){
  return true;
}else if(!thruth){
  return false;
}else{
  throw new Error('What is going on??');
}
```
#### Good
```javascript
if (truth) {
  return true;
} else if (!thruth) {
  return false;
} else {
  throw new Error('What is going on??');
}
```

-----
## Loops 
**1.** Loops should have a space after the loop keyword (for - while), and before the opening curly brace.
#### Bad
```javascript
for(var i = 0; i < array.length; i++){
  // do stuff
}
```
#### Good 
```javascript 
for (var i = 0; i < array.length; i++) {
  // do stuff
}
```

**2.** The statements in the for loop declaration should have spaces between them.
#### Bad
```javascript
for (var i = 0;i < array.length;i++) {
  // do stuff
}
```
#### Good 
```javascript
for (var i = 0; i < array.length; i++) {
  // do stuff
}
```

-----
## Operators
**Quick vocabulary lesson:** A **unary** operator is an operator that acts on only one value, like the bang (`!`) sign. A **binary** operator is an operator that acts on two values, like less than (`<`) or divide (`/`). **NOTE:** `+` and `-` can be both unary *and* binary, depending on their usage. `-5` denotes a negative five, and `-` acts as a unary operator. `6 - 5` is a calculation, and `-` acts as a binary operator.

**1.** Unary operators should not have a space between them and the value they are acting on.
#### Bad
```javascript
! true;
```
#### Good 
```javascript
!true;
```

**2.** Binary operators should have a space to either side separating them from the values they are acting on.
#### Bad
```javascript
5+5;
6===5;
```

#### Good 
```javascript
5 + 5;
6 === 5;
```

-----
## Variable Declaration
**1.** Variables should be declared at the top of their scope whenever possible. 

**2.** You should have spacing between the equals sign, the variable, and the value you are setting the variable to.
#### Bad
```javascript
var test='hello world';
```
#### Good 
```javascript
var test = 'hello world';
```

-----
## Functions
**1.** There should be a space between the closing parenthesis of the parameters and the opening curly brace for the code block.
#### Bad
```javascript
function test(){
  // do something
}
```
#### Good 
```javascript
function test() {
  // do something
}
```

**2.** There should not be a space between the function name (or the function keyword, when not using `var`).
#### Bad 
```javascript 
function test () {
  
}

var test = function () {
  
}
```
#### Good 
```javascript
function test() {
  
}

var test = function() {
  
}
```

**3.** There should not be a space between the function name and argument parenthesis when calling a function.
#### Bad
```javascript
test ();
```
#### Good 
```javascript
test();
```

**4.** There should be a space between each declared parameter, and each passed argument.
#### Bad
```javascript
function test(one,two,three) {
  
}

test('ichi','ni','san');
```
#### Good 
```javascript
function test(one, two, three) {
  
}

test('ichi', 'ni', 'san');
```