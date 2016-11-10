
## Pointers 

Unlike float and string, mars does not have an object literal. Instead there are "reference" literals which return "Object" when evaluated at run-time<sup>[1](#f1)</sup>. 

There are two key reference types: "Reference" which has a raw id, and "Named" which holds a string. Currently, named objects search at runtime ( via scope FindValue ) to resolve their object. We should be able to move this to compile time... someday.

There are also null references which return null objects. Null values are legal and can be used in most expressions. References which specify ids or names when there is no such object, are considered invalid and will raise errors.

Note: there are also no object list literals, only literal lists of references.

<a name="f1">1</a>: Mars started out life with a reference primitive ( instead of an object primitive ) but it didnt work well in practice. A reference primitive implies frequent "is valid" checks. An object primitive implies the data is valid ( or null )  simply by having the value.
