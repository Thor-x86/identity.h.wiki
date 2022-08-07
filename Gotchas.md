`identity.h` is might be considered hacky like well-known [Boost Preprocessor](https://www.boost.org/doc/libs/1_79_0/libs/preprocessor/doc/index.html) library, due to C Macro nature of not having string manipulation and iteration support. Thus, we expect several flaws including:

# GCC-specific problem

There is an unsolvable compilation error with GCC compiler when you're trying to use `IDENTITY` directly to `switch-case` or `enum`. The root cause is...

```c
enum example_e
{
	EXAMPLE_ITEM_1 = "this is a string"[5],
};
```

...illegal in `gcc` but completely fine in `clang`. Unfortunately, `identity.h` extract characters from a string behind the scene. To solve this, you have two mutually exclusive solutions:

- Keep using GCC, but avoid writing `enum` and `switch-case`
- ...or Use Clang to keep both `enum` and `switch-case` exist in your source code

# Limited string length

By default, `identity.h` limits string size up to 64 characters (trailing NUL character doesn't count) to not burden your compiler unnecessarily. You can increase the limit but you have to build this library yourself with this command instead.

```bash
MAX_ITERATION=<input_number_here> make
```

Replace `<input_number_here>` to your own desired limit number, it must be an integer. Keep in mind that if the limit is too big then your compiler become a lot slower. Decide wisely.

# Literal string only!

You'll get an error if you do this:

```c
const char *plugin_id_str = "my.project.cool_plugin";
identity_t plugin_id = IDENTITY(plugin_id_str);
```

That's because compiler has no idea how long the string is when you assign it into `char*` then use it as an input of `IDENTITY()`.

This also **won't work on Clang** but works on GCC v12 (or newer).

```c
const char plugin_id_str[] = "my.project.cool_plugin";
identity_t plugin_id = IDENTITY(plugin_id_str);
```

To solve these, you have to use Macro as below.

```c
#define PLUGIN_ID_STR "my.project.cool_plugin"
const char plugin_id_str[] = PLUGIN_ID_STR; // Use this at runtime if you need its string form
identity_t plugin_id = IDENTITY(PLUGIN_ID_STR);
```

# Always declare as global variable!

`identity.h` supposed to calculate in compile-time. To make sure it happens, write this:

```c
identity_t plugin_id = IDENTITY("my.projects.cool_plugin");

int main(int argc, char **args)
{
	// ...
}
```

...instead of this:

```c
int main(int argc, char **args)
{
	identity_t plugin_id = IDENTITY("my.projects.cool_plugin"); // Don't do this!
	// ...
}
```