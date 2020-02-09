## DAG 1

### MOTIVATION
The art of programming is the skill of controlling complexity.
A sense of what a good program looks like is developed in practice, not learned from a list of rules.

### WHAT IS JAVASCRIPT
JavaScript (introduced in 1995) is also used in more traditional websites to provide various forms of interactivity and cleverness. It is important to note that JavaScript has almost nothing to do with the programming language named Java.

A standard document was written to describe the way the JavaScript language should work so that the various pieces of software that claimed to support JavaScript were actually talking about the same language. This is called the ECMAScript standard, after the Ecma International organization that did the standardization. In practice, the terms ECMAScript and JavaScript can be used interchangeably—they are two names for the same language.

ECMAScript is the standard upon which JavaScript is based, and it’s often abbreviated to ES. The current ECMAScript version is ES2018. It was released in June 2018. The members of TC39 (JS committee) are companies involved in JavaScript and browser vendors, including Mozilla, Google, Facebook, Apple, Microsoft, Intel, PayPal, SalesForce and others. ES.Next is a name that always indicates the next version of JavaScript.

### YOU DON’T KNOW JS YET
Typical paradigm-level code categories include procedural, object-oriented (OO/classes), and functional (FP):
* Procedural style organizes code in a top-down, linear progression through a pre-determined set of operations, usually collected together in related units called procedures.
* OO style organizes code by collecting logic and data together into units called classes.
* FP style organizes code into functions (pure computations as opposed to procedures), and the adaptations of those functions as values. 
Paradigms are neither right nor wrong. They're orientations that guide and mold how programmers approach problems and solutions, how they structure and maintain their code.

JavaScript is most definitely a multi-paradigm language. You can write procedural, class-oriented, or FP-style code, and you can make those decisions on a line-by-line basis instead of being forced into an all-or-nothing choice.

Backwards compatibility means that once something is accepted as valid JS, there will not be a future change to the language that causes that code to become invalid JS.

Compare backwards compatibility to its counterpart, forwards compatibility. Being forwards-compatible means that including a new addition to the language in a program would not cause that program to break if it were run in an older JS engine. JS is not forwards-compatible, despite many wishing such, and even incorrectly believing the myth that it is. HTML and CSS, by contrast, are forwards-compatible. 

Transpiling is a contrived and community-invented term to describe using a tool to convert the source code of a program from one form to another.

Historically, scripted or interpreted languages were executed in generally a top-down and line-by-line fashion; there's typically not an initial pass through the program to process it before execution begins. Parsed languages usually also perform code generation before execution, so it's not that much of a stretch to say that, in spirit, they're compiled languages. JS source code is parsed before it is executed. JS is a compiled language.

Step back and consider the entire flow of a JS source program:
1. After a program leaves a developer's editor, it gets transpiled by Babel, then packed by Webpack (and perhaps half a dozen other build processes), then it gets delivered in that very different form to a JS engine.
2. The JS engine parses the code to an AST.
3. Then the engine converts that AST to a kind-of byte code, a binary intermediate representation (IR), which is then refined/converted even further by the optimizing JIT compiler.
4. Finally, the JS VM executes the program. 

### FUN FUN FUNCTION VIDEO
Hoisted = variables on top in function 
Vergeet je ze? Dan plaatst JS ze uit de scrope, daarom “use strict”;
Declare a function and at the same time run it by doing this:    ( function blabalbabla ) ()
Let blocks scope… only accessible inside ??? can be reassigned
Const = can’t change value -> u can’t reassign it!


### VALUES, TYPES, AND OPERATORS
"This is the first line\nAnd this is the second"
The following line will produce the string "concatenate": "con" + "cat" + "e" + "nate"
`half of 100 is ${100 / 2}`    When you write something inside ${} in a template literal, its result will be computed, converted to a string, and included at that position. The example produces “half of 100 is 50”.
The && operator represents logical and.
The || operator denotes logical or.
Not is written as an exclamation mark (!).


### CONVENTIONS JS GUIDE SYNTAX 
// This is a JavaScript-style comment
When declaring variables and constants, use the let and const keywords, not var.
let status = (age >= 18) ? 'adult' : 'minor'; (eerste is true, tweede wanneer false)

let myName = 'Chris';
console.log(`Hi! I'm ${myName}!`);

When inserting strings into DOM nodes, use Node.textContent: (Not Element.innerHTML)
let text = 'Hello to all you good people';
const para = document.createElement('p');
para.textContent = text;

When using for/for...of loops, make sure to define the initializer properly, with a let keyword

When adding items to an array, use push()
const pets = [];
pets.push('cat');

Error handeling:
try {
  console.log(results);
}
catch(e) {
  console.error(e);
}

	Output
\'	single quote
\"	double quote
\\	backslash
\n	newline
\r	carriage return
\t	tab
\b	word boundary
\f	form feed


## DAG 2

### THE CODING TRAIN - FUNCTION BASICS VIDEO
calling a function (een functie executeren/uitvoeren)
defining a function (een functie aanmaken)
p5 library (setup functions like setup (1x) en draw (over and over again)) in red

Modularity (je code verdelen in stukken door variabele en functions) parenthesis
Reusability (al je code executeren in 1 function). -> arguments en parameters


### THE NET NINJA - MODERN JAVASCRIPT FUNCTIONS (VIDEO)
Functions = objects
Declareren VS. invoken/uitvoeren/executeren

Function expression (function in var):    const speak = function () {    };
Invoke:     speak ();

Normale functions hoeven geen semicolom (;)

Hoisting : functions aan de bovenkant van de files zodat je ze overal kan oproepen
Hoisting gebeurd niet bij function expressions!! fijn omdat er dan geen chaos ontstaat

parameters alleen scope in function

‘goodmorning ${name} ‘

arrow functions:

const calcArea = radius  => { 
};

const calcArea = (radius, volume) => {   
};

const calcArea = () => { 
};


Methods: are functions but in combination with a datatype or object

let resultTwo = name.toUpperCase();
console.log(resultTwo);

Callback function: een functie als argument in een function



### JAVASCRIPT BOOK - FUNCTIONS

Higher Order Functions

calling and sending a function
it has input and output

functions are values
use functions as values or as functions in functions(composition)
filter function is een soort loop

## DAG 3

### WHAT IS AN ARRAY

Array is a list of values, they have an index nr (0,1,2,3 etc.)
var num = [}
;

objects hebben een key en een value

git = version control = controle over terug naar vorige versie file, most recent file
github = interface voor hosten van je project, project management
markdown = voor read.me ``` of 4 spaties

	italic = Writing in Markdown is _not_ that hard!
	bold = I **will** complete these lessons!

### Methods
//methods (functie gedeclareerd in een object, dus onderdeel van iets anders)
console.log(person.age);
//console is het object, log is de method
console.log(person.name.length);
// .length is een method

Je hebt ook de methods Filter, Map en Reduce. Bij .map kun je een nieuwe array aanmaken. Met .filter kun je alle waardes die true zijn (of false) selecteren en in een nieuwe array stoppen. Bij .reduce ga je zover tot je maar 1 waarde over houd (de winnaar van wielrennen bijvoorbeeld).

array.reduce((sum, student){
}


## Dag 4

### Functions (book)
Parameters boven, argumenten in aanroepen van functie (onder)

Some functions produce a value, such as power and square, and some don’t, such as makeNoise, whose only result is a side effect. 

Global scope (general) en function scope (functions oftwel local bindings; ze zijn alleen lokaal te gebruiken) en block scope (bijv. bij if else).

Let en const are local bindings. Var kan wel eens lekken.

JavaScript leest eerst de creation state en daarna de runtime state! (CALL STACK)
1) Compile/creation state: var, function aanmaken
2) Runtime state: values of variabele, function calls en assignments

Nesting en scope
var global = "hoogste niveau scope, bovenaan je js, hier kan je altijd bij en overal aanroepen";
Wanneer dit in een functie staat, kun je deze er buiten niet aanroepen (zie een functie als gate-keeper -> function scope).
Block scope geldt alleen voor var, die heeft toestemming om buiten de gate-keepers te gebruiken (bijv. in if statements)

The set of bindings visible inside a block is determined by the place of that block in the program text. Each local scope can also see all the local scopes that contain it, and all scopes can see the global scope. This approach to binding visibility is called lexical scoping.

A function value can do all the things that other values can do—you can use it in arbitrary expressions, not just call it. It is possible to store a function value in a new binding, pass it as an argument to a function, and so on. 

HOISTED
functions (en variabele) worden gehoisted, dus je kunt ze voordat (erboven) ze zijn aangemaakt al roepen

Function declarations are not part of the regular top-to-bottom flow of control.

Arrow functions

```const power = (base, exponent) => {
  let result = 1;
  for (let count = 0; count < exponent; count++) {
    result *= base;
  }
  return result;
};


```const square1 = (x) => { return x * x; };
const square2 = x => x * x; ```


## Dag 5

### Promises
Je kan niet zoveel callbacks gebruiken, dan wordt het chaos.  Daarom gebruik je een promise (het is een object!) Het is in een state
States: pending, fulfilled, rejected

Fetch is a function

let promise = fetch (url);

.then() (when its fullfilled)
.catch() (when its rejected)

fetch(var van een url).then(function).catch(gotError);

of zo:

fetch(urlVar)
    .them(function(respons){
       return data.json();
    }).catch(function(error) {
       console.log(error);
    });


Simpele maier: async & await keywords

