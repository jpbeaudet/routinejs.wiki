Router.js
=========

Router.js is a module that provides a simple way to manage multiple routines and execute them in parallel or sequentially.

Classes
-------

### Evaluator

A class that provides a way to evaluate a function.

#### Constructor

javascriptCopy code

`constructor(evaluatorFunction: Function)`

Creates a new instance of `Evaluator` with the specified `evaluatorFunction`.

#### Methods

##### `evaluate()`

javascriptCopy code

`evaluate(): any`

Evaluates the `evaluatorFunction` and returns its result.

### Routine

A class that represents a routine.

#### Constructor

javascriptCopy code

`constructor(evaluator: Evaluator)`

Creates a new instance of `Routine` with the specified `evaluator`.

#### Methods

##### `then(successHandler: Function)`

javascriptCopy code

`then(successHandler: Function): Routine`

Adds a success handler to be executed when the routine succeeds.

##### `catch(failureHandler: Function)`

javascriptCopy code

`catch(failureHandler: Function): Routine`

Adds a failure handler to be executed when the routine fails.

##### `addSubRoutine(routine: Routine)`

javascriptCopy code

`addSubRoutine(routine: Routine): Routine`

Adds a child subroutine to be executed as part of the routine.

##### `execute()`

javascriptCopy code

`execute(): void`

Executes the routine by evaluating the `evaluator`, executing success and failure handlers as appropriate, and executing any child subroutines.

### SubRoutine

A specialized type of `Routine` that can be used as a child routine of another `Routine`.

#### Constructor

javascriptCopy code

`constructor(evaluator: Evaluator)`

Creates a new instance of `SubRoutine` with the specified `evaluator`.

#### Methods

##### `setParentRoutine(routine: Routine)`

javascriptCopy code

`setParentRoutine(routine: Routine): SubRoutine`

Sets the parent routine of the sub-routine.

### Promise

A class that provides a simple way to manage multiple routines and execute them in parallel or sequentially.

#### Constructor

javascriptCopy code

`constructor()`

Creates a new instance of `Promise`.

#### Methods

##### `addRoutine(routine: Routine)`

javascriptCopy code

`addRoutine(routine: Routine): Promise`

Adds a `Routine` instance to the `Promise`.

##### `addQueue(queue: string)`

javascriptCopy code

`addQueue(queue: string): Promise`

Sets the execution queue type for the `Promise`. Valid options are "parallel" and "waterfall".

##### `execute()`

javascriptCopy code

`execute(): void`

Executes the routines in the `Promise` according to the chosen queue type.

Usage
-----

Here is an example of how to use Router.js:

javascriptCopy code
```

const { Routine, SubRoutine, Promise, Evaluator } = require('router');

const routine1 = new Routine(new Evaluator(() => true))
  .then(() => console.log('Routine 1 succeeded'))
  .catch(() => console.log('Routine 1 failed'));

const routine2 = new Routine(new Evaluator(() => true))
  .then(() => console.log('Routine 2 succeeded'))
  .catch(() => console.log('Routine 2 failed'));

const subRoutine1 = new SubRoutine(new Evaluator(() => true))
  .setParentRoutine(routine1)
  .then(() => console.log('Sub-routine 1 succeeded'))
  .catch(() => console.log('Sub-routine 1 failed'));

const subRoutine2 = new SubRoutine(new Evaluator(() => true))
  .setParentRoutine(routine2)
  .then(() => console.log('Sub-routine 2 succeeded'))
  .catch(() => console.log('Sub-routine 2 failed'));

const promise
```
