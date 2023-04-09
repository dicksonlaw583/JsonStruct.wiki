# Function Listings

## Encoding Functions

### `jsons_clone(thing): thing`
Return a deep clone of the given thing.

### `jsons_decode(jsonstr): thing`
Decode the given JSON text.

### `jsons_decode_safe(jsonstr): thing`
Decode the given JSON text, but use `JsonStruct` to represent JSON objects. See: [Safe Mode](limitations#safe-mode)

### `jsons_encode(thing): string`
Encode the given thing as JSON.

### `jsons_encode_formatted(thing): string`
Encoding the given thing as pretty-printed JSON.

### `jsons_encrypt(thing, [enckey], [encfunc])`
Encode the given thing as JSON and return the encrypted result. You may optionally specify the key, or a custom function/script taking a string input and key and returning a string.

### `jsons_decrypt(jsonencstr, [enckey], [encfunc])`
Decrypt the given encrypted JSON text, then decode it as JSON and return the result. You may optionally specify the key, or a custom function/script taking a string input and key and returning a string.

### `jsons_decrypt_safe(jsonencstr, [enckey], [encfunc])`
Decrypt the given encrypted JSON text, then decode it as JSON and return the result. `JsonStruct` will be used to represent JSON objects instead of untyped structs (see [Safe Mode](limitations#safe-mode)). You may optionally specify the key, or a custom function/script taking a string input and key and returning a string.

## Save/Load Functions

### `jsons_load(fname): thing`
Load from the given file, decode its contents as JSON and return the result.

### `jsons_load_safe(fname): thing`
Load from the given file, decode its contents as JSON and return the result. `JsonStruct` will be used to represent JSON objects instead of untyped structs (see [Safe Mode](limitations#safe-mode)).

### `jsons_load_encrypted(fname, [enckey], [encfunc]): thing`
Load from the given encrypted file, decode its decrypted contents as JSON, then return the result. You may optionally specify the key, and/or a custom function/script taking a string input and key and returning a string.

### `jsons_load_encrypted_safe(fname, [enckey], [encfunc]): thing`
Load from the given encrypted file, decode its decrypted contents as JSON, then return the result. `JsonStruct` will be used to represent JSON objects instead of untyped structs (see [Safe Mode](limitations#safe-mode)). You may optionally specify the key, and/or a custom function/script taking a string input and key and returning a string.

### `jsons_save(fname, thing)`
Save the given thing into the given file as JSON.

### `jsons_save_encrypted(fname, thing, [enckey], [encfunc])`
Save the given thing into the given file as encrypted JSON. You may optionally specify the key, and/or a custom function/script taking a string input and key and returning a string.

### `jsons_save_formatted(fname, thing, [indent], [maxDepth], [colon], [comma])`
Save the given thing into the given file as pretty-printed JSON.

## Safe Mode

### `new JsonStruct(...)`
You can use this if you want to encode a JSON object containing key values that are otherwise not valid variable names (e.g. GML keywords, global variable names, non-alphanumeric-non-underscore characters, [forbidden variable names](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Overview%2FStruct_Forbidden_Variables.htm)). The constructor takes key-value pairs as arguments.

Instances of this class can also be returned from decoding functions ending in `_safe`.

**Example (note: `score` is a GML built-in global variable and cannot be normally used as a struct key name)**
```
var data = new JsonStruct(
	"name", "Alice",
	"score", 583
);
var jsonstr = jsons_encode(data); //{"name":"Alice","score":583}
```

#### Methods
- `get(key)`: Get the value stored in the given key.
- `keys()`: Get an array of keys among entries stored in this `JsonStruct`.
- `set(key, value)`: Set the value stored in the given key.
- `size()`: Return the number of entries in this `JsonStruct`.
