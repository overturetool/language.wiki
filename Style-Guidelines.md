This page provides guidance on the presentation of specifications that are submitted to the standard library. The aim is to ensure consistency of presentation across the library.

* Each module/class commences with the [standard copyright](https://github.com/overturetool/language/wiki/Standard-Library-Copyright).
* Following the copyright is a comment describing the purpose of the module/class.
* Use clear and simple language in comments.
* All comments to be in English.
* All exports from a module must be made explicit; do not use 'exports all'. The list of exports should include all those items (types, values, functions, operations) that an external client would find of value. Supporting definitions remain internal.
* For classes, there should be public exports for items of value to an external client. All other items are private to the class. Instance variables should be private, and exported via public getter and setter methods. A class item, if proposed to be protected, will be considered on a case-by-case basis.
* Precede each type definition with a descriptive comment.
* Precede each value definition with a descriptive comment.
* Precede each function definition with a descriptive comment.
* Precede each operation definition with a descriptive comment.
* Module, class, type, value, function and operation names should be reflective of their purpose.
* Type variable names should be a single lower case letter (e.g. **@a**).
* _Need to define conventions for module, class, type, value, function and operation names? Camel case, use underscore instead of space, initial upper case, all upper case for values, etc._
* Strictly adhere to the syntax in the [Language Reference Manual](http://overturetool.org/documentation/manuals.html) (a VDM support tool may be more lenient than the language specification).
* Indentation steps should be 2 spaces; tabs should not be used.
* The submission must be compatible with all versions of Overture since the most recent minor release; if the current release is X.Y.Z, the most recent minor release is X.Y.0.
* Warnings should be avoided where possible, but may be accepted with justification.

Below is an example module that follows the style guidelines.

`This will be populated after the first successful library submission.`