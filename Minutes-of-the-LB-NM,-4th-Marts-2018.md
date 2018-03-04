Present: NB, AH, PJ, KP, TO, PC, LC. Minutes by PJ.

The meeting started at 11:00.

## 0. Forming the Language Board for 2018

The LB was formed at last weeks core meeting:

* Peter W. V. Tran-Jørgensen
* Paul Chisholm
* Ken Pierce
* Anne Haxthausen
* Nick Battle
* Tomohiro Oda
* Luís Diogo Couto

Everyone agreed that KP will continue as Convener and PJ will continue as Secretary.

## 1. Minutes of previous meeting

The minutes of the meeting held at the 17th December 2017 were reviewed and accepted.

## 2. Status of open actions

PC: Create a wiki page that documents the process for submission, review and approval of standard library entries (similar to the way the RM process is documented).

PC has made quite some progress here - see

https://github.com/overturetool/language/wiki/Library-Submissions

A number of issues have been discussed, clarified, the draft wiki pages have been updated accordingly.

Two outstanding issues before we can publish the pages:

1 - Clarify and document the testing requirement. There has been some discussion on this topic. I would like a volunteer with testing experience to edit the wiki pages with a proposed approach. PJ will write something for this part (action on PJ).

2 - Identifier naming conventions. PC will put up a first proposal for this soon as a basis for discussion. He expects to have it ready by the end of the weekend.

TO: Update the LRM based on issue 40.

TO has updated the LRM, and issue 40 "Access specifier grammar is not clear" has been closed. Action can be closed.

NB: Create wiki page that highlights the differences between Overture and the LRM.

The current version of the page is available [here](https://github.com/overturetool/language/wiki/Differences-between-Overture-and-VDMTools).

NB checked the existing wiki page, and whether it described all the things we found, which it did. Action closed.

TO: Update the LRM based on RC 45.

That has been taken care of, the RC "Semantics of Totality" has already been closed. Action can be closed.

PT: As LB secretary, email LB informing that all members step down and execute self-nomination for LB 2018 if they so desire.

That's been taken care of, the LB for 2018 has already been formed. Action can be closed.

## 3. Discussion of open RMs and issues raised

**RM #42 Generalise Measure Clause**

Available in VDMJ, Overture 2.6.0 and VDMTools. RM closed.

**RM #43 Raised - More flexible syntax for function arguments**

Community discussion ended on January 17, 2018.

People seem a bit mixed about this RM. The discussion we've had so far
is recorded on [Github](https://github.com/overturetool/language/issues/43).

People in favor of this RM would argue that it's only a minor addition to the syntax (you can still use the old form, if you prefer).

Some argue that be a mistake unless we did "the whole thing" and made operators behave the same way.
(like treating len as a function). For example, if you can write `f x` and `len s` then you could argue that one would expect `len` to be a function that you can pass as a value. However, this is not the case. The same holds for `inds`, `card`, etc.

Based on the discussion, there was a vote about whether this RM should be accepted or not.

5 members voted against this RM, 1 member voted in favor of the RM, and 1 member abstained from voting.

The RM was therefore rejected.

**RC #44 Total Functions**

LRM only allows total functions to be specified at outermost level. Overture and VDMTools allow arbitrarily nested total function specifications. Essentially tools allow use of +> wherever -> can appear, but the LRM says that it is not allowed.

PGL: has posted a comment on Github:

https://github.com/overturetool/language/issues/44#issuecomment-352256413

PGL’s comment provides some history on this topic. PGL states he does not have a strong opinion either way, but prefers a solution that will not break existing models. The only other comment is PC's where he argues that arbitrarily nested total function types are advantageous from a specification perspective.

Either way, the tools are more liberal than the LRM spec. We should aim for consistency.

PC proposed we update the LRM to reflect the tools for the reasons outlined in the RC comment.

It is not entirely clear to the LB what PGL is trying to say in his comment. Ken will try to craft a clear question for PGL to get some more input on this RC. This RC remains open.

**RC #45 Semantics of Totality**

This has been clarified by the LB. A proposal has been made to update the LRM. TO offered to make the update.

As described in the actions, TO has made the update and the RC has been closed.

## 4. Working Groups

**PO workgroup**: No progress.

**Standard library workgroup**: The next step is to set up a wiki page that documents the process.

## 5. Additional Github issues

[Issue 41](https://github.com/overturetool/language/issues/41)

The work on this issue is captured by PC's action, described above.

[Issue 33](https://github.com/overturetool/language/issues/33)

No progress on this working group as far as I'm aware.

[Issue 34](https://github.com/overturetool/language/issues/34)

No progress on this working group as far as I'm aware.

It does seem like there's little interest in the working groups (issue
33 and issue 34). We should consider putting them on hold, and closing
the corresponding Github issues, to keep the tracker simpler. The issues
can always be opened again.

## 6. Other Business

TBD.

## 7. Open actions

PC: Create a wiki page that documents the process for submission, review and approval of standard library entries 
(similar to the way the RM process is documented).

Let's aim to have it published before next NM.

PJ: Clarify and document the testing requirement for library submissions

Some ideas: Use VDMUnit for testing VDM++ library submissions. Propose a structured approach for testing VDM-SL library submissions. Propose to use combinatorial testing, if applicable.

Meeting closed 12:06 - 1 hour 6 minutes.