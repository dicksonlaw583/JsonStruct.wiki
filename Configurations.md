# Configurations

This library can be configured to your project's needs in the `__JSONS_CONFIG__` script. Available options are:

- `JSONS_REAL_ENCODER`: Specifies the function to use for encoding real values. Can be any of the following:
    - `string`: (default) Encode using `string()` with up to 2 decimal digits.
    - `jsons_real_encoder_string_format`: Encode using `string_format()` with up to 15 decimal digits.
    - `jsons_real_encoder_detailed`: Encode using an adaptive encoder that aims to preserve as many digits as possible, possibly using scientific notation.
    - Any function name taking one real argument and returning a string.

- `jsons_conflict_mode(...)`: Defaults conflict mode to on (`true`) or off (`false`).
	- `true`: Decode JSON objects to `JsonStruct` structs, which can handle arbitrary keys but have a more verbose syntax.
	- `false` (default): Decode JSON objects to plain structs, which have a more convenient syntax but cannot handle keys that are otherwise not valid variable names (e.g. GML keywords, global variable names, non-alphanumeric-non-underscore characters).