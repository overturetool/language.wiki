Present: KP, TO, AH. Minutes by TO.

The meeting started at 11:00 (CET).

Conveyer: KP Secretary: TO

## 1. Minutes of previous meeting

## 2. Status of open actions

- KP to run the list of things we've tried to get the Annotations feature to work with the IDE by Kenneth.

Done. Kenneth replied by email.
```
[Re: annotations in Overture]
It is not an easy fix because in Overture the parser and type checker are loaded by a class loader once, 
and these definitions are then exported to the rest of the IDE. So parsing and type checking it with new 
classes is probably pretty difficult to handle, because it requires another class loader to hold the class 
definitions and I don’t know how these could be sent from the parser to the type checker if that class loader 
doesn’t know the new classes. Do we know anyone with a very good understanding on the Equinox class loader 
stuff in Eclipse? Short story, it's not an easy fix and I don’t know how to fix it if it is even possible
```

- NB to ask DH to submit RMs/RCs.

Done. RC49 and RC50 are posted.

## 3. Discussion of open RMs and issues raised

[RC #44 Total Functions](https://github.com/overturetool/language/issues/44)

No progress. We still need help on Overture.

[Issue #46 VDM Annotations](https://github.com/overturetool/language/issues/46)

We still need help on Overture.

[RC #49 Expression and Statement Clarifications]

[RC #50 Inconsistency with eq_T and ord_T signatures]

## 4. Working Groups

[Discussion of OOs issues](https://github.com/overturetool/language/issues/34)

No progress.

[Documenting the complete set of POs for VDM](https://github.com/overturetool/language/issues/33)

No progress

## 5. Additional Github issues

None

## 6. Other Business

None

## 7. Open actions

None
Meeting closed 11:30 - 30 minutes.