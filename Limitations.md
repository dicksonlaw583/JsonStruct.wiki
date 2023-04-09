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

## Safe Mode

You may use decoding/decrypting functions ending in `_safe` to handle JSON objects containing key values that are otherwise not valid variable names (e.g. GML keywords, global variable names, non-alphanumeric-non-underscore characters, [forbidden variable names](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Overview%2FStruct_Forbidden_Variables.htm)).

Here is an example of a JSON object that requires safe-mode decoding because it conflicts with a built-in global variable name (`score`):
```
{
	"name": "Alice",
	"score": 583
}
```

To access the `score` key, use `jsons_decode_safe()`:
```
var jsonData = jsons_decode_safe(@'{
	"name": "Alice",
	"score": 583
}');
show_message("Score: " + string(jsonData.get("score")));
```
