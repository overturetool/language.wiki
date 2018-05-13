Library submissions should, if possible, include at least one test suite that checks that the library extension behaves as expected. Please see the [review checklist](https://github.com/overturetool/language/wiki/Library-Submission-Review-Checklist) for further details.

## VDM-SL

For VDM-SL proposals, test submissions could be presented as a module that contains a single test runner operation (or function) that computes the individual test results. One way to do this is to have each VDM-SL test return `true` if it passes and `false` otherwise. By following this approach, one can run the full test suite by computing the conjunction of the individual test results, as shown below. For the tests to succeed, `runFullSuite()` must return `true`.

```
...
runFullSuite: () ==> bool
runFullSuite() ==
  return test1() and test2() and ... testN();
```

## VDM++ and VDM-RT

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

## Combinatorial testing

Library submissions may also be validated using [combinatorial testing](http://raw.github.com/overturetool/documentation/master/documentation/VDM10LangMan/VDM10_lang_man.pdf) as long as they meet the requirements on the [review checklist](https://github.com/overturetool/language/wiki/Library-Submission-Review-Checklist).