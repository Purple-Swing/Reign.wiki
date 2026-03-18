### Searching for Discord

When the **OriginSystem** calls **Action_OnUpdate**, the Discord System attempts to search for if Discord is present to update the **current RPC status**. If Discord is not present it is instantly disposed and stops attempting to search.

<hr>

### Setting New RPC Details

The Discord System has many functions to update specific values, such as:

* SetTimestamp(long)
* SetDescription(string)
* SetPreview(string)
* SetState(string)
* etc.

<hr>