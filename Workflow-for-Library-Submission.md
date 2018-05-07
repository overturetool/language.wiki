The following page describes the process through which Members of the Community may suggest additions or changes to the VDM standard library. This forms part of the Overture Community Process (OCP), in support of the definition of the Language Board (LB). The process involves the Language Board and a [Community](https://github.com/overturetool/language/wiki/Community) member.
## Step 1. Submission (Originator)
* The originator creates a new module/class or updates an existing module/class from the standard library. The submission must be consistent with the [style guidelines](https://github.com/overturetool/language/wiki/Style-Guidelines) and [package hierarchy](https://github.com/overturetool/language/wiki/Package-Hierarchy).
* The originator is encouraged to provide both VDM-SL module and VDM++ class variants of the submission. This is not mandatory, either may be submitted on its own.
* The originator obtains and populates the [Template for Library Submissions](https://github.com/overturetool/language/wiki/Template-for-Library-Submissions).
* The originator submits the completed template by raising an issue in the Overture [language issues repository](https://github.com/overturetool/language/issues).
* It is preferred the proposer forks the https://github.com/overturetool/documentation repository and submits the proposal as a pull request. In cases where the proposer is not able to do this, the submission may be attached to the proposal issue.
* At the submission stage the originator should also provide a [test module](https://github.com/overturetool/language/wiki/Testing-Library-Submissions), if possible, but that is not mandatory at this stage.
## Step 2. Review (LB)
* The LB assigns the label **Library Submission** to the issue raised by the originator.
* The Language Board (LB) assigns at least two members to review the Library Submission (LS). If any LB members are part of the submission, they are excluded from the review process.
* The assignment of reviewers takes place no later than the next LB after the proposal is submitted.
* The assigned LB members review the LS guided by the [review checklist](https://github.com/overturetool/language/wiki/Library-Submission-Review-Checklist).
* The outcome is either: **accepted as is**, **accepted with modification**, or **rejected**.
* The originator is informed of the outcome. The notification will be not more than eight weeks from original submission date.
* If the outcome is **accepted with modification**, the originator is notified of the modification, revises the submission, and resubmits (step 1).
* If the outcome is **rejected**, the originator is notified of the reason for rejection.
## Step 3. Test Module (Originator)
* If not provided previously, the originator creates and submits a [test module](https://github.com/overturetool/language/wiki/Testing-Library-Submissions) that validates the submission.
* In the case of an update to an exisiting library module/class, the existing test module is to be updated.
## Step 4. Verification and Acceptance (LB)
* The LB members who reviewed and approved the submission review the test module against the [review checklist](https://github.com/overturetool/language/wiki/Library-Submission-Review-Checklist) and verify the submission passes all tests.
* The new/revised module/class is submitted to the Standard Library GitHub Repository.