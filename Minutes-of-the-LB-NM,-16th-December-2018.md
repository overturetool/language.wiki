Present: LC, PC, PJ. Minutes by PJ.

The meeting started at 11:00.

## 1. Minutes of previous meeting

The minutes of the meeting held at the 18th November 2018 were reviewed and accepted.

## 2. Status of open actions

NB: Initiate discussion about the annotations feature on Github. Does this change require an RM or can it be implemented directly in the tools?

NB created [issue #46](https://github.com/overturetool/language/issues/46) to track the discussion about annotations in VDM. Action closed.

## 3. Discussion of open RMs and issues raised

[RC #44 Total Functions](https://github.com/overturetool/language/issues/44)

NB made some progress with the proof obligations for the total function RM. Simple cases are not controversial, but there are some subtle cases to do with curried functions where some or all of the functional parts are total (like `f: nat -> nat +> nat`), which affects how the PO is constructed. You seem to need a "is_defined" operator to do this. NB has sent an email to PGL and JF asking for heir view, but currently he hasn't heard back from them.

[Issue #46 VDM Annotations](https://github.com/overturetool/language/issues/46)

NB moved the experimental implementation over to using embedded comments rather than "real" language constructs. We need to decide whether this is an RM or not. Based on the Github discussion people tend to lean towards embedding annotations in comments. Perhaps the point about using comments is that they are "transparent" to the language and this is a pure tool matter.

Some questions discussed at the meeting.

1. Are annotations allowed to have side effects?
  * Can annotations call operations? What about pure operations? Are operation counters affected?
2. What should the annotation syntax? E.g. must annotations appear on the form `Annotation(arg1, ..., argN)` are should arbitrary expressions be supported?

Regarding 1: The members present at the meeting seem to be in favor of *not* allowing annotations to have any side effects.
Regarding 2: The members present at the meeting seem to prefer the simple syntax `Annotation(arg1, ..., argN)`.

## 4. Working Groups

[Discussion of OOs issues](https://github.com/overturetool/language/issues/34)

No progress.

[Documenting the complete set of POs for VDM](https://github.com/overturetool/language/issues/33)

No progress.

## 5. Additional Github issues

[LRM: grammar for sequence comprehensions is wrong](https://github.com/overturetool/documentation/issues/17)

Nick proposed the LRM changes and PJ updated the LRM. Action closed.

## 6. Other Business

By the end of the year the LB will step down and new members must be elected for 2019. All of this will be announced via the core mailing list. Those who want to join the LB must reply to this email stating their desire to do so before the next core meeting. We aim to have an odd (yet flexible) number of members for voting reasons. If an even number of people volunteer, an election process will be started at first core meeting in 2019.

## 7. Open actions

PJ: Announce via core that all members step down and execute the election process in order to find LB members for 2019.

Meeting closed 11:46 - 46 minutes.