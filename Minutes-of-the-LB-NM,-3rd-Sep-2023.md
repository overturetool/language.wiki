Present: KP, NB, TO, AH; Minutes by NB

Convener: KP Secretary: TO

The meeting started at 11:00 (CEST).

1. Minutes of the previous meeting

   Minutes reviewed and accepted.

2. Status of open actions

   There were no open actions from the last meeting.

3. Discussion of open RMs and issues raised

* [RC #50 Inconsistency with eq_T and ord_T signatures](https://github.com/overturetool/language/issues/50)

  Two issues remained on this: whether to allow users to use the `T!` syntax explicitly; and precisely what form of sort the `ord_T` function should implement (hence, what the PO(s) should require of it).

  The meeting decided that the `T!` syntax should *not be available* by default, but that it could be enabled by a language switch. The documentation for this will be added to the LRM as an Appendix, to allow the feature to be referenced, without confusing the main description (which will be updated). The form of the `ord_T` sort and the consequence for POs was delegated to LF, who volunteered to provide this earlier.

4. Working Groups
* Discussion of OOs issues

   No progress

* Documenting the complete set of POs for VDM

   No explicitly progress here, though note the improvements to the POs raised by issue #50.

5. Additional Github issues

   None.

6. Other Business

   None.

7. Open actions

* LF: To investigate the most appropriate type of sort to constraint `ord` clauses, and define the POs required. See [issue](https://github.com/overturetool/language/issues/50#issuecomment-1501595576)
* NB: draft an Appendix for the LRM describing the behaviour of T! types, if enabled.

Meeting closed 11:38 - 38 minutes.
