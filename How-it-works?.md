It uses a **dead simple, lightweight** XOR hash function:

```
f(s, i, x) = (s[i] ^ x) * 17
```

Where:

- s = an input string
- i = position of current character index
- x = hash result of previous character, if currently first character (i == 0) then x = 11

That function is being executed for each character of a string from left to right (first character to last character). However, due to limitation of C Macro, the hash algorithm must be executed in reverse (right to left, last to first). Thus, we're going to use this function instead:

```
f(s, n, i, x) = (s[i < n ? n - 1 - i : 0] ^ x) * 17
```

Where `n` is length of the string (`s`).

That equation seems intimidating, right? But don't worry! All you have to do is using this easy-peasy macro in your source code:

```c
#include <stdlib.h>
#include <stdio.h>

// This is how you use it
#include <identity.h>
identity_t plugin_id = IDENTITY("my.projects.cool_plugin");

int main(int argc, char **args)
{
	printf(
		"ID at source code: %s\n"
		"Size of ID at source code: %lu bytes\n"
		"ID at compiled binary: 0x%llX\n"
		"Size of ID at compiled binary: %lu bytes\n", // Notice the comma!
		"my.projects.cool_plugin",
		sizeof("my.projects.cool_plugin"), // 24 Bytes
		plugin_id,
		sizeof(plugin_id)); // 8 Bytes
	return EXIT_SUCCESS;
}
```

There is also `IDENTITY_INT("...")` macro that do the same job, except it outputs an integer with the most optimal size for the targeted processor architecture, mostly 4 or 8 bytes.

You can cast it to smaller data type (like char or short int) with a cost: **more frequent [hash collision](https://en.wikipedia.org/wiki/Hash_collision)**.