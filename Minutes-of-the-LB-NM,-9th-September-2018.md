Present: AA, BB, CC Minutes by PJ.

The meeting started at 11:xy.

## 1. Minutes of previous meeting

The minutes of the meeting held at the 13th May 2018 were reviewed and accepted.

## 2. Status of open actions

PJ: Announce via core that the library submission workflow is ready.

That has been taken care of. Action closed.

## 3. Discussion of open RMs and issues raised

[RC #44 Total Functions](https://github.com/overturetool/language/issues/44)

Questions:

- Should total functions be allowed to have pre-conditions? This can make sense (the insert example)

-  Is a function with no arguments is effectively total? Is `...f() == 1/0` total?

- Will we update the LRM and add a comment saying that the standard is more restrictive?

- So should we raise an error if a function that has an empty parameter set is declared partial?

- One interesting case is with lambda expressions. They are assumed to yield partial function types currently, and there is no way to indicate that you intend the function to be total.

- We should also consider what effect this has, if any, on the list of POs that we generate when total/partial functions are used - eg. a total function definition might require a PO to check the claim, and assigning a partial function value to a total function variable might also require a PO (or is this an error?)

## 4. Working Groups

[Discussion of OOs issues](https://github.com/overturetool/language/issues/34)

No progress.

[Documenting the complete set of POs for VDM](https://github.com/overturetool/language/issues/33)

No progress.

## 5. Additional Github issues

TBD.

## 6. Other Business

TBD.

## 7. Open actions

TBD.

Meeting closed ab:cd - ef minutes.