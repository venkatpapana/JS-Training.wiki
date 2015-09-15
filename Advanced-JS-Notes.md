this
====

Call-sight

1. "new" keyword: 
	a) creates a brand new empty obj
	b) brand new obj is gets linked to diff obj
	c) brand new obj is bound to "this" for the purpose of that func call
	d) if there is no return stmt, implicitly adds a return this; stmt

2. explicit binding: .call(), .apply(): first arg is this obj - hard binding to predictable this binding

3. implicit binding rule: calling object's scope
4. default binding rule: strict mode: undefined, non-strict mode: global


closure
-------
closure is when a "function" "remembers" its lexical scope even when the function is executed outside that lexical scope.

It is not a snapshot of the lexical scope, it referes to that exact same objs.


classic module pattern
-----------------------
1) there must be an outter wrapped func (iife / normal func) that must be executed.
2) it should return one or more inner functions with clouse over inner private scope.


modified module pattern: instead of returning an anonomuous obj., give it some name, e.g. poublicAPI.

adv.: stylistic, keeping a ref to api, we can modify the api at runtime, we can add/remove methods/props.


