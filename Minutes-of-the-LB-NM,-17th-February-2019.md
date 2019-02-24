Present: NB, PJ, LF, TO, LC, KP, PC. Minutes by PJ.

The meeting started at 11:00.

## 1. Minutes of previous meeting

The minutes of the meeting held at the 16th December 2018 were reviewed and accepted.

## 2. Status of open actions

- PJ: Announce via core that all members step down and execute the election process in order to find LB members for 2019.

At the last core meeting all eight candidates were elected for the LB for 2019. To avoid voting issues Anne offered to give up voting rights. Thank you for that.

As announced at the last core meeting the LB members for 2019 are as follows:

* Peter W. V. Tran-Jørgensen
* Luís Diogo Couto
* Tomohiro Oda
* Leo Freitas
* Nick Battle
* Ken Pierce
* Anne Haxthausen
* Paul Chisholm

KP was re-elected as Convener and PJ as Secretary.

## 3. Discussion of open RMs and issues raised

[RC #44 Total Functions](https://github.com/overturetool/language/issues/44)

Some time ago NB made some progress with the proof obligations for the total function RM. Simple cases are not controversial, but there are some subtle cases to do with curried functions where some or all of the functional parts are total (like f: nat -> nat +> nat), which affects how the PO is constructed. You seem to need a "is_defined" operator to do this. NB has sent an email to PGL and JF asking for heir view. PGL added comments to the GitHub issue saying that the use/necessity for the new "defined_" operator is valid and so the POs that VDMJ is producing are OK.

NB added a request to the issue to ask whether anyone else would be interested in trying to make the corresponding change to Overture's POG. The VDMJ change is all in one commit, and really it just requires some subtle AST tree manipulation to create the POs (which is easier in VDMJ because they're just strings!). It's healthy if more people are involved in making RM changes to Overture.

LC is willing to look into the corresponding Overture changes. He is busy at the moment but if things are not working out then we'll adapt.

[Issue #46 VDM Annotations](https://github.com/overturetool/language/issues/46)

We're currently working on getting the annotations feature to work in Overture (it's already available in VDMJ). It's available via Overture's command-line interface but getting it to work with the IDE/UI has turned out to be complicated. In short we're struggling with making the JAR (that contains the user's custom annotations) visible to the Eclipse/OSGi plugins that trigger parsing (which happens as you type) and type-checking (which happens when you save the model sources). Among many things we've tried to:

1. "wrap" the JAR file in a plugin and installing it in Overture and

2. setting a property -DLIB_LOCATION=/absolute/path/to/lib_dir and using
 external: in the MANIFEST files: Bundle-Classpath:
 .,external:$LIB_LOCATION$/my-annotations.jar"

So far we haven't had much luck with getting it to work. PJ has sent en email to one of the Modelio developers that explains the problem. Currently, we're awaiting his reply.

## 4. Working Groups

[Discussion of OOs issues](https://github.com/overturetool/language/issues/34)

No progress.

[Documenting the complete set of POs for VDM](https://github.com/overturetool/language/issues/33)

No progress.

## 5. Additional Github issues

None.

## 6. Other Business

KP is hoping to submit a project proposal that looks at breaking down VDM into smaller blocks with semantics that can be mixed and matched, e.g. SL + concurrency. Essentially a framework in which these can be defined.

## 7. Open actions

- NB: Propose a plan for kick starting the PO working group.

Meeting closed 12:07 - 67 minutes.