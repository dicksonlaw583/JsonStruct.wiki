# Configurations

This library can be configured to your project's needs in the `__JSONS_CONFIG__` script. Available options are:

## Number Encoding

- `JSONS_REAL_ENCODER`: Specifies the function to use for encoding real values. Can be any of the following:
    - `string`: (default) Encode using `string()` with up to 2 decimal digits.
    - `jsons_real_encoder_string_format`: Encode using `string_format()` with up to 15 decimal digits.
    - `jsons_real_encoder_detailed`: Encode using an adaptive encoder that aims to preserve as many digits as possible, possibly using scientific notation.
    - Any function name taking one real argument and returning a string.

## Pretty-Print Formatting Defaults for `jsons_encode_formatted` and `jsons_save_formatted`

- `JSONS_FORMATTED_COMMA`: The default comma character sequence when encoding JSON arrays and objects.
    - If set to `","`, the commas will be compact without spacing on either side.
    - If set to `", "`, the commas will have a trailing space.
    - If set to `" , "`, the commas will have a space on both sides.
- `JSONS_FORMATTED_COLON`: The default colon character sequence when encoding JSON objects.
    - If set to `":"`, the colons will be compact without spacing on either side.
    - If set to `": "`, the colons will have a trailing space.
    - If set to `" : "`, the colons will have a space on both sides.
- `JSONS_FORMATTED_INDENT`: The default indentation character sequence when encoding JSON arrays and objects.
    - If set to `"  "`, the indentation will use 2 spaces.
    - If set to `"    "`, the indentation will use 4 spaces.
    - If set to `"\t"`, the indentation will use the tab character.
- `JSONS_FORMATTED_MAX_DEPTH`: The default maximum indentation depth beyond which further nested levels will be displayed inline.
    - If set to 0, the encoded result will be completely inline.
    - If set to `infinity`, the encoded result will have no maximum indentation depth.
