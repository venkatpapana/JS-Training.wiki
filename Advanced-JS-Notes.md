Scope
=====
Hoisting
--------
JS compiler first looks for all the declarations (variables, functions) and hoisted to top
then executes.
during execution phase - all the "var's" will be disappears and assignments will takes place.
For LHS reference variables, if local scope tree doesn't have a ref., then global scope will create a new ref. and returns (only in non strict mode). Not true in case of RHS.

Function declaration Vs expression:
If first word in the statement should be "function" keyword its a declaration otherwise expression.
eg. 
function abc() {
}

var xyz = function abc() {
}

In case of expression (named expression) the function name (abc in the above eg.) exists inside its local scope, but in case of definition, its available in the parent scope (i.e. global scope)

3 advantages with named func. expression vs un-named func. expression:
1. we can refer the function with-in its body (so that we can do recursions, un-binding the handlers,...)
   we cant rely on "this" for this purpose as this depends on the calling method
2. useful while debugging, stack traces shows the name of the func
3. self documented

Function is the atomic unit of scope, but as of ES3 catch block of try-catch will have a blocked scope.

Scopes: Lexical scope, Dynamic Scope
------
Lexical scope: Author time/compiler time scope

Dyanmic: this



Context vs. Scope
=================
Scope: is nothing but the space where to look for the variables/identifiers.

Every function invocation has both a scope and a context associated with it. 
Fundamentally, scope is function-based while context is object-based. 
In other words, scope pertains to the variable access of a function when it is invoked and is unique to each invocation.

**Context** is always the value of the this keyword which is a reference to the object that “owns” the currently executing code.


this
====

Call-sight

1. "new" keyword:
  1.         creates a brand new empty obj
  1.         brand new obj is gets linked to diff obj (prototype object)
  1.         brand new obj is bound to "this" for the purpose of that func call
  1.         if there is no return stmt, implicitly adds a return this; stmt

1. explicit binding: .call(), .apply(): first arg is this obj - hard binding to predictable this binding

1. implicit binding rule: calling object's scope
1. default binding rule: strict mode: undefined, non-strict mode: global


Closure
-------
closure is when a "function" "remembers" its lexical scope even when the function is executed outside that lexical scope.

It is not a snapshot of the lexical scope, it referes to that exact same objs.


**classic module pattern**

1. there must be an outter wrapped func (IIFE/ normal func) that must be executed.
1. it should return one or more inner functions with clouse over inner private scope.


**Modified module pattern**: instead of returning an anonomuous obj., give it some name, e.g. publicAPI.

adv.: stylistic, keeping a ref to api, we can modify the api at runtime, we can add/remove methods/props.

Object-Oriented
----------------

"new": Every single 'object' is built by a constructor function.


A constructor makes an object "linked to" its own "prototype".





