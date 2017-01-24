# Unicode Errors

A common error when building a paper have a Python error which ends with something along the lines of:
```
UnicodeDecodeError: 'ascii' codec can't decode byte 0xe2 in position 229: ordinal not in range(128)
```
which indicates a non-ASCII character is somewhere in the document. Common Unicode characters which are easy to miss include smart quotes ( “ ” ‘ ’), the em dash (—), and accented letters.

# Grouped Citations

How do I include multiple citations in a single block? I want something like [1-3], as opposed to [1][2][3].

To group three citations together, the format is very similar to a normal citation, except only the first citation in the list uses a `#`. This makes the citation look like `[#Alice, Bob, Charlie]` which seems a bit odd, but is correct.