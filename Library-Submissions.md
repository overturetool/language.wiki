## Library Submissions (LS)
The VDM languages (VDM-SL, VDM++ and VDM-RT) provide a comprehensive collection of primitive types and functions based on discrete mathematics. There are many general purpose types and functions that are applicable across domains. Those employing VDM, if their specifications are to be complete, would have to define these types and functions in their specifications from scratch. Examples are:
* functions that define sorting and search on sequences;
* functions concerning partitions of a set;
* a data type that represents dates, times and durations and their corresponding characteristics.

Any popular programming language is accompanied by a comprehensive library that significantly reduces the implementation effort. Specification is no different. We want to identify elements that are commonly used across many specifications in different domains and provide those as a standard library. The effort to construct a specification is reduced, allowing greater focus on the problem domain, and reducing the possibility of error.
* Any member of the [Community](https://github.com/overturetool/language/wiki/Community) may submit a Library Submission (LS) by following the [Workflow for Library Submission](https://github.com/overturetool/language/wiki/Workflow-for-Library-Submission).
* The LB must process all LSs equally and in a timely manner.
* The Originator may withdraw a submitted LS at any time prior to termination of the process by informing the Convener and Secretary.
* Inclusion of an accepted LS in a tool that supports VDM is at the discretion of the tool maintainers, and is not within the purview of the LB.
* All submissions must be open source and include a [standard copyright](https://github.com/overturetool/language/wiki/Standard-Library-Copyright).

Changes in the VDM Language Specification may render an item in the library invalid. Changes that render a library item invalid will be identified during the [Request for Modification](https://github.com/overturetool/language/wiki/Workflow-for-Requests-for-Modification) process. When an incompatible change occurs, the Language Board will endeavour to manage the update to the library item, seeking assistance from the originator of the package or other community members. Should it not be feasible to update an incompatible library, the package may, at the discretion of the Language Board, be removed from the standard libraries.

The following links govern the library submission process. The submission workflow will guide you through them.
* [[Workflow for Library Submission]]
* [[Style Guidelines]] and [[Package Hierarchy]]
* [[Template for Library Submissions]]
* [[Testing-Library-Submissions]]
* [[Library-Submission-Review-Checklist]]
* [[Standard-Library-Copyright]]