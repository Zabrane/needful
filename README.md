# Needful

**Rust-like type checking for C, at zero runtime cost.**

[`needful.h`][needful-h-raw] is a single header that brings `Option(T)`,
`Result(T)`, non-null `Need(T)`, type-safe casts, and compile-checked comments
to C codebases -- without the code ceasing to be C.

Documentation: **<https://needful.metaeducation.com>**

## The thirty-second version

Here is a bug every C programmer has shipped. A function can come back empty,
and the only thing that says so is a comment:

```c
User* Find_User(const char* name);  // returns NULL if there's no such user

void Welcome(const char* name) {
    User* user = Find_User(name);
    Send_Mail(user, "Welcome!");    // no warning, even at -Wall... and it
}                                   // crashes the first time there's no user
```

With Needful, the comment moves into the type. One word changes:

```c
Option(User*) Find_User(const char* name);
```

Your ordinary C build does not notice, because this is the *entire*
definition it sees:

```c
#define Option(T)  T
```

Same compiler, same binary, same bug. But now compile that **same file** as
C++ with Needful's checks switched on -- a second job in CI, not a port -- and
the same macro becomes a wrapper type. The line that forgot about `NULL` no
longer builds:

```text
welcome.c(4): error C2440: 'initializing': cannot convert from
    'needful::OptionWrapper<User *>' to 'User *'
```

So you fix it, in C, and both builds pass:

```c
void Welcome(const char* name) {
    Option(User*) user = Find_User(name);
    if (user)
        Send_Mail(unwrap user, "Welcome!");
}
```

**Ship the C. Let a C++ compiler check it harder.** There is no runtime
library, no code generator, and no tool to install beyond a C++ compiler.

The same approach gives you errors that can't be silently dropped
([`Result(T)`][result]), output parameters checked for direction
([`Sink(T)`][contra]), casts that say what they are for ([`cast()`][cast]),
and comments that fail the build when they go stale
([`possibly()`, `dont()`][comments]).

It is a type-discipline layer, not a memory-safety layer: it will not stop a
use-after-free or a buffer overrun. The site lists that and the other
[weak points][weak-points] up front.

## Using it

1. Copy [`needful.h`][needful-h-raw] into your project and `#include` it.
   Commit it. Your project still clones and builds as plain C, with no
   submodules and nothing else to fetch.

2. Opt into the short names (`Option`, `unwrap`, ...) by defining
   `NEEDFUL_DEFINE_ALL_SHORTHANDS` before the include. Without that, every
   name has `needful` in it (`NeedfulOption`, `needful_unwrap`,
   `Corrupt_If_Needful`, ...) and stays out of your way. The one exception is
   `nullptr`, which pre-C23 C gets as a macro unless you set
   `NEEDFUL_NO_NULLPTR_SHIM` to `1` ([why][nullptr]).

3. For the checked build, clone [needful-enhanced][needful-enhanced-repo] next
   to `needful.h` (leave it out of your repository), then compile as C++ with
   `-DNEEDFUL_CPP_ENHANCED=1 -Werror`. Developers and CI get the checks;
   people building your release do not need it. [Setup details][setup].

## What is in this repository

| File | |
|---|---|
| `needful.h` | The library. This is the only file you need. |
| `needful-result-hooks-singlethreaded.h` / `.c` | Optional: ready-made failure storage for `Result(T)`, as one global. |
| `needful-result-hooks-threadlocal.h` / `.c` | Optional: the same, with thread-local storage. |

`Result(T)` is the one feature that needs a few lines of project-supplied
code, to say where a pending failure is kept. The hook files are two
ready-made answers; you can as easily write your own. Nothing else in
`needful.h` needs them.

The C++ files that add the checking live in a separate repository, because a
shipping build never uses them:

<https://github.com/metaeducation/needful-enhanced/>

## License

MIT. See [LICENSE](LICENSE).

[needful-h-raw]: https://raw.githubusercontent.com/metaeducation/needful/refs/heads/main/needful.h
[needful-enhanced-repo]: https://github.com/metaeducation/needful-enhanced/
[nullptr]: https://needful.metaeducation.com/setup#nullptr
[setup]: https://needful.metaeducation.com/setup
[result]: https://needful.metaeducation.com/result
[contra]: https://needful.metaeducation.com/contra
[cast]: https://needful.metaeducation.com/cast
[comments]: https://needful.metaeducation.com/comments
[weak-points]: https://needful.metaeducation.com/#the-weak-points
