For consistency of presentation, the following guidelines are provided for the naming of various kinds of identifiers. The common styles are:

**camel case**
* Consists of alphanumerics, words are juxtaposed, and the initial letter of each word is upper case except first word. Example: `camelCaseIdentifier`.

**upper camel case**
* As for camel case except the first letter is upper case. Example: `UpperCamelCaseIdentifier`.

**all CAPS**
* Consists of alphanumerics with all letters upper case. Words are separated by underscores. Example: `ALL_CAPS_IDENTIFIER`.

The kinds of identifier employed by the dialects of VDM and the naming style are as follows.

**upper camel case**:
* Module name
* Class name
* System name
* Type name
* Record name
* State name

**all CAPS**:
* Value name

**camel case**:
* Function name
* Operation name
* Composite type field name
* Instance variable name
* Pattern identifier (These appear extensively, such as function/operation arguments, and `let`, `lambda`, `cases`, `inv`, `eq` and `ord` bound variables.)

**Others**:
* Polymorphic type variable - single lower case letter (preceded by '@')