Present: NB, LC, PJ, PC, TO. Minutes by PJ.

The meeting started at 11:00.

## 1. Minutes of previous meeting

The minutes of the meeting held at the 9th September 2018 were reviewed and accepted.

## 2. Status of open actions

None.

## 3. Discussion of open RMs and issues raised

[RC #44 Total Functions](https://github.com/overturetool/language/issues/44)

We need to agree on how PO generation is affected by this RC. Once that's done we can go ahead and update the tools.

## 4. Working Groups

[Discussion of OOs issues](https://github.com/overturetool/language/issues/34)

No progress.

[Documenting the complete set of POs for VDM](https://github.com/overturetool/language/issues/33)

No progress.

## 5. Additional Github issues

[LRM: grammar for sequence comprehensions is wrong](https://github.com/overturetool/documentation/issues/17)

One of PGL's students identified a problem with the grammar for sequence comprehensions
The issue was initially raised as a tool issue, but was later moved to the documentation repository.

Nick will propose the LRM changes and PVJ will go ahead and update the LRM.

## 6. Other Business

Nick has been doing some work with Leo which led Nick adding annotations in VDMJ. These annotations work in a way similar to Java annotations (e.g. @Override). The idea is that you can add @Name(args) to a definition, statement or expression and use that to influence the type-checker, interpreter, POG, code-generator and so on. The system even allows you to define your own annotations.

Currently, this is implemented by adding AnnotatedStatement and AnnotatedExpression nodes to the AST. These nodes then get processed much the same as the definition/statement/expression that they "wrap", but the analyses get a change to jump in too.

The LB was discussing whether it would be necessary to raise an RM as this change affects the parser, but it isn't a language change as such - the functionality would not affect a spec's meaning. For now, we'll create an issue in the LB's Github repository and discuss whether this feature can be implemented directly in the tools or if an RM is needed.

## 7. Open actions

NB: Initiate discussion about the annotations feature on Github. Does this change require an RM or can it be implemented directly in the tools?

Meeting closed 11:47 - 47 minutes.