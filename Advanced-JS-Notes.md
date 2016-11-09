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

Object-Orienting
----------------

"new": Every single 'object' is built by a constructor function.


A constructor makes an object "linked to" its own "prototype".





