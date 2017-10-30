## Regex commands

These commands take a regex and a string, and return various values, regarding the regex and string.

An uppercase second value returns the list flattened. If the first character is a `g`, the regex is case sensitive, and an `r` is case insensitive.

|Command|Description|
|:-:|:-:|
|`gb`/`rb`|Checks if the start of the string matches the regex|
|`gc`/`rc`|Checks if any substring matches that regex|
|`gf`/`rf`|Findall regex command|
|`gg`/`rg`|Group regex command|
|`gm`/`rm`|Does the string match the regex?|
|`gp`/`rp`|Split on regex|
|`go`/`ro`|Findor regex command|
|`gs`/`rs`|Regex substitute|
|`gu`/`ru`|Substitute non-matches|
