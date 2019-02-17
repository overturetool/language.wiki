Present: NB, PJ, LF, TO, LC, KP. Minutes by PJ.

The meeting started at 11:00.

## 1. Minutes of previous meeting

The minutes of the meeting held at the 16th December 2018 were reviewed and accepted.

## 2. Status of open actions

- PJ: Announce via core that all members step down and execute the
  election process in order to find LB members for 2019.

At the last core meeting all eight candidates were elected for the LB for 2019. To avoid voting issues Anne offered to give up voting rights. Thank you for that.

As announced at the last core meeting the LB members for 2019 are as follows:

Peter W. V. Tran-Jørgensen
Luís Diogo Couto
Tomohiro Oda
Leo Freitas
Nick Battle
Ken Pierce
Anne Haxthausen
Paul Chisholm

## 3. Discussion of open RMs and issues raised

[RC #44 Total Functions](https://github.com/overturetool/language/issues/44)

Some time ago NB made some progress with the proof obligations for the total function RM. Simple cases are not controversial, but there are some subtle cases to do with curried functions where some or all of the functional parts are total (like f: nat -> nat +> nat), which affects how the PO is constructed. You seem to need a "is_defined" operator to do this. NB has sent an email to PGL and JF asking for heir view, but currently he hasn't heard back from them. In addition PJ tried to poke PGL via email but he also hasn't heard back.

There was slightly more progress on the total functions RM. NB did hear back from PGL, and he added comments to the GitHub issue. Basically he is saying that the use/necessity for the new "defined_" operator is valid and so the POs that VDMJ is producing are OK.

NB added a request to the issue to ask whether anyone else would be interested in trying to make the corresponding change to Overture's POG. The VDMJ change is all in one commit, and really it just requires some subtle AST tree manipulation to create the POs (which is easier in VDMJ because they're just strings!). It's healthy if more people are involved in making RM changes to Overture (not just you and me).


[Issue #46 VDM Annotations](https://github.com/overturetool/language/issues/46)

We're currently working on getting the annotations feature to work in Overture (it's already available in VDMJ). It's available via Overture's command-line interface but getting it to work with the IDE/UI has turned out to be complicated. In short we're struggling with making the JAR (that contains the user's custom annotations) visible to the Eclipse/OSGi plugins that trigger parsing (which happens as you type) and type-checking (which hapens when you save the model sources). Among many things we've tried to:

1. "wrap" the JAR file in a plugin and installing it in Overture and

2. setting a property -DLIB_LOCATION=/absolute/path/to/lib_dir and using
 external: in the MANIFEST files: Bundle-Classpath:
 .,external:$LIB_LOCATION$/my-annotations.jar"

So far we haven't had much luck with getting it to work. I'll try to send en email to one of the Modelio developers tomorrow that clearly explains the problem. Maybe they have some suggestions for what can be done.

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

Meeting closed 11:ab - cd minutes.