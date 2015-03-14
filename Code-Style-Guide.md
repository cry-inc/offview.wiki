For an consistent coding style please consider the following rules:

* `lowerCamelCase` for methods and variables
* `UpperCamelCase` / `PascalCasing` for classes, interfaces and other types
* Brackets for classes and functions in an extra line
* Opening brackets after control statements like if, switch, for and while in the same line
* Put also single line control statements into brackets
* Put a space between the statement and the condition to distinguish `while (x)` and `myMethod(x)`
* Use comments in the [Doxygen](Doxygen) style
* No hungarian notation! -> No types in variable names, for example `iCount`
* Setter and Getter always in Qt style, `setSize(int s)` and `size()` NOT `getSize()`!
* Code lines should be less than 80 chars
* Put text output always in the `tr()` function for i18n
* Mark to-do's in the code with `@todo`, see [Doxygen](Doxygen)