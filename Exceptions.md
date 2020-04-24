# Exceptions

## `JsonStructParseException`

This exception type is thrown when an error occurs while decoding a JSON string.

- `pos`: Indicates the position in the string at which the parsing error occurred.
- `description`: A rough description of what the error is.
- `toString()`: Return a message containing the description and the position above.

## `JsonStructTypeException`

This exception type is thrown when a non-supported type is being encoded at the top level.

- `value`: Indicates the value that is being encoded.
- `toString()`: Return a message containing a brief description of the problem.