The following page describes the process through which Members of the [[Community]] may suggest changes to the VDM language. This forms part of the Overture Community Process (OCP), in support of the definition of the Language Board. Parts of this process involve the Language Board only, while others involve the whole [[Community]]: 

* Step 1 is initiated by a [[Community]] member.
* Steps 2 and 4 involve the Language Board (who may seek expert advice form [[Community]] members).
* Step 5 involves the Originator, LB and tool developers from the [[Community]].


## Step 1. Submission (Originator) ##

* The member submitting an RM is called the Originator. 
* The Originator must format the RM using the [[Template for Requests for Modification]].
* The Originator should submit the RM as an 'issue' to the GitHub tracker: https://github.com/overturetool/language/issues/
* For submissions requiring privacy or limited circulation during Initial Consideration, the Originator should contact the Convener prior to discuss these requirements.

## Step 2. Initial Consideration (LB) ##

After submission, the LB will take the following actions.

1. Judgement and Classification
 * *Description:* Judge and classify the RM. The classification can be one of:  
   * **Not well-defined** The RM cannot be processed by the LB since either it is incomplete (does not contain all the necessary elements that constitute an RM), or is ambiguous.
    * **Fundamental** The RM may have a significant impact on the semantics of the language, and therefore cannot be decided upon in a responsible manner without the presence of adequate language documentation as a point of reference.
    * **Out of Scope** This means that the RM is not considered to be relevant to the language definition.
    * **Advanceable** This means that the RM can be decided upon, even in the absence of documentation on the language semantics.
 * *Responsible:* All LB members
 * *Channel:* E-mail
 * *Timing:* Five (5) working days 
 * *Remarks:* Advanceable RMs continue in the process. Otherwise the process terminates, with the RM being **rejected** and the Originator notified. The Originator is welcome to revise the RM and resubmit in the future.

2. Appointment of Owner
 * *Description:* One LB member is appointed *Owner*, responsible for progress and convergence of the discussion on the RM.
 * *Responsible:* Convener 
 * *Channel:* E-mail
 * *Timing:* As soon as possible after Step 1.
 
3. Expert Advice
 * *Description:* Decide if advice from external experts is needed and ask for this advice if this is the case. 
 * *Responsible:* Convener 
 * *Channel:* E-mail
 * *Timing:* As soon as possible after Step 1.
 
4. Internal Discussion
 * *Description:* Discussion of the RM. 
 * *Responsible:* LB members and external experts (as appropriate), guided by the Owner. 
 * *Channel:* GitHub issue tracker, email, or NM at critical points in the discussion or if the RM is very controversial. Discussions outside of the issue tracker should be appended to the issue to ensure they are recorded.
 * *Timing:* 4 weeks (1 NM cycle). 
 * *Remarks:* If no agreement on a decision can be reached then the Convener decides whether to refer it back to the proposer, community or experts, or accept a majority view. 

5. Decision
 * *Description:* Reach a decision on the RM
 * *Responsible:* All LB members
 * *Channel:* NM
 * *Remarks:* If no agreement on a decision can be reached then the Convener decides whether to refer it back to the proposer, community or experts, or accept a majority view. 

* The LB may return one of three verdicts: **rejected**, **approved subject to revision** **approved** unmodified.
* Certain rejected RMs may be turned into a Working Group. These are typically RMs that do not fit the RM workflow but still raise valid issues that must be addressed.
* The Secretary shall communicate the verdict to the Originator, with an explanation where appropriate.
* Rejection of an RM terminates the workflow.
* For RMs approved subject to revision, the Originator may revise the RM in accordance suggest changes and pass it back to the Secretary for final approval. The Convener may approve such an RM independently or in consultation with the LB.  
* Approved RMs move to the next phase (Community Discussion).

## Step 3. Community Discussion (all community members) ##

* Community Discussion is open to all [[Community]] members. 
* Discussion takes place on the GitHub issue page for the RM.
* Contributions can be made by email and will be appended to the GitHub issue page by the Secretary.
* At the start of Community Discussion, the Secretary shall announce the following to the mailing list:
  * the text of the RM;
  * a link to the GitHub issue page where the discussion will take place;
  * reasons for the approval of the RM;
  * any technical issues identified during the initial consideration phase; and
  * a date for the conclusion of discussion. The default deadline is 8 weeks - this allows for two LB NMs and for Core to be notified during their own NM. 
* The discussion shall then be carried out in a constructive manner by the Overture Community members, terminating at the specified date.
* The LB may choose extend the deadline for discussion to ensure the RM is considered fully.

## Step 4. Deliberation (LB) ##

* The LB shall consider the RM, taking into account the content of the Community Discussion phase.
* The LB may return one of three verdicts: **rejected**, **approved subject to revision** and **approved** unmodified.
* The Secretary shall communicate the verdict to the Originator, with an explanation where appropriate.
* Rejection of an RM terminates the process.
* For RMs approved subject to revision, the Originator may revise the RM in accordance suggest changes and pass it back to the Secretary for final approval. The Convener may approve such an RM independently or in consultation with the LB.  
* Approved RMs move to the next phase (Community Discussion).

## Step 5. Execution (Originator, developers, LB) ##

* The LB shall appoint a team (including the Originator) to carry out the RM and validate its successful completion against the measures described in the RM.
* Once implementation and validation testing have been completed, the LB must update the Language Reference Manual (LRM) to reflect changes made.
* If the team reports that it cannot successfully implement the changes, the RM is referred back to the LB for a decision on how to proceed.

