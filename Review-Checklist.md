## Specification Checklist
* Review specification against [style guidelines](https://github.com/overturetool/language/wiki/Style-Guidelines).
* Ensure all comments are grammatically correct, free of spelling errors, and understandable.
* Where an existing library module is updated, pay particular attention to any modifications that could invalidate existing specifications using the module.

## Test Checklist
* A test module must include at least one test for every type invariant.
* A test module must include at least one test for the equality relation of a type where such a relation is defined.
* A test module must include at least one test for the order relation of a type where such a relation is defined.
* A test module must include at least one test for every function/operation/method in the module under test.
* A test of a function/operation/method must, where relevant, address the pre- and post-condition of the function/operation/method.
* ????

## Testing library submissions

Library submissions should, if possible, include at least one test suite that checks that the library extension behaves as expected. Guidelines for this are provided below.

### VDM-SL

For VDM-SL proposals, test submissions could be presented as a module that contains a single test runner operation (or function) that computes the individual test results. One way to do this is to have each VDM-SL tests return `true` if it passes and `false` otherwise. By following this approach, one can run the full test suite by computing the conjunction of the individual individual test results, as shown below. For the tests to succeed, we'd expect `runFullSuite()` to return `true`.

```
...
runFullSuite: () ==> bool
runFullSuite() ==
  return test1() and test2() and ... testN();
```

### VDM++ and VDM-RT

VDM++ and VDM-RT library submissions should use Overture's `VDMUnit` framework to specify test cases (see the [Validated Designs for Object-oriented Systems book](http://overturetool.org/publications/books/vdoos/) for additional details). An example that demonstrates how this can be done is shown below. Specifically, this example shows a single test (i.e. operations or function starting with "test") that checks whether the operation `someFeature` returns an even number. The `runFullSuite` operation will run all tests contained in `MyTest`.

```
class MyTest is subclass of TestCase

operations

public testOne : () ==> ()
testOne () == Assert`assertTrue("Expected `someFeature` to generate an even number ",
                                someFeature() mod 2 = 0);

...

public runFullSuite : () ==> ()
runFullSuite () == 
let	
  ts: TestSuite = new TestSuite(self),
  result = new TestResult()
  in
  (
    ts.run(result);
    IO`print(result.toString());
  );

end MyTest
```

### Combinatorial testing

Library submissions may also be validated using [combinatorial testing](http://raw.github.com/overturetool/documentation/master/documentation/VDM10LangMan/VDM10_lang_man.pdf).