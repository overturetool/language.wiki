## Specification Checklist
* Review specification against [style guidelines](https://github.com/overturetool/language/wiki/Style-Guidelines).
* Ensure all comments are grammatically correct, free of spelling errors, and understandable.
* Where an existing library module is updated, pay particular attention to any modifications that could invalidate existing specifications using the module.

## Testing Checklist
* A [test module](https://github.com/overturetool/language/wiki/Testing-Library-Submissions) (or class) must include at least one test for every type invariant.
* A test module must include at least one test for the equality relation of a type where such a relation is defined.
* A test module must include at least one test for the order relation of a type where such a relation is defined.
* A test module must include at least one test for every function/operation/method in the module under test.
* A test of a function/operation/method must, where relevant, address the pre- and post-condition of the function/operation/method.