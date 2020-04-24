# Function Listings

## Encoding Functions

### `jsons_clone(thing): thing`
Return a deep clone of the given thing.

### `jsons_decode(jsonstr): thing`
Decode the given JSON text.

### `jsons_encode(thing): string`
Encode the given thing as JSON.

### `jsons_encrypt(thing, [enckey], [encfunc])`
Encode the given thing as JSON and return the encrypted result. You may optionally specify the key, or a custom function/script taking a string input and key and returning a string.

### `jsons_decrypt(jsonencstr, [enckey], [encfunc])`
Decrypt the given encrypted JSON text, then decode it as JSON and return the result. You may optionally specify the key, or a custom function/script taking a string input and key and returning a string.

## Save/Load Functions

### `jsons_load(fname): thing`
Load from the given file, decode its contents as JSON and return the result.

### `jsons_load_encrypted(fname, [enckey], [encfunc]): thing`
Load from the given encrypted file, decode its decrypted contents as JSON, then return the result. You may optionally specify the key, and/or a custom function/script taking a string input and key and returning a string.

### `jsons_save(fname, thing)`
Save the given thing into the given file as JSON.

### `jsons_save_encrypted(fname, thing, [enckey], [encfunc])`
Save the given thing into the given file as encrypted JSON. You may optionally specify the key, and/or a custom function/script taking a string input and key and returning a string.