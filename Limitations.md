# Limitations

- Only the following types are supported (the `thing` placeholder type):
	- String
	- Number
	- Array
	- Struct
	- Undefined
	- Boolean
- Except for `JsonStruct`, structs built using constructors and the `new` operator will not retain their `instanceof()` type.
- Circular references are not supported, and will crash if given as input.