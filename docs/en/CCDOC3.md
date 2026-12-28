---
title: "Understanding comcom.h"
description: "A detailed explanation of comcom.h — the runtime header that powers parsing, backtracking, and code generation in the compiler-compiler."
lang: en
---

# Understanding `comcom.h`

![](../images/concept-03-comcom-header.jpg)

We will now examine the runtime mechanisms in `comcom.h`, focusing on four main topics.

- returning to a branch point with `setjmp` / `longjmp`
- controlling whitespace skipping with `combine()`
- backtracking through `back()`
- the roles of `print()`, `genNum()`, `spoolOpen()`, and `spoolClose()`

## The World of `longjmp`

The C functions `setjmp()` and `longjmp()` are not used very often, but their basic behavior is straightforward. Let us start with an example.

<div class="codeblock-title">Sample code using `longjmp`</div>

```c
#include <setjmp.h>
int main()
{
    jmp_buf a;
    if (!setjmp(a)) {
        printf("before long jump\n");
        longjmp(a, 1);
        printf("after long jump\n");
    } else {
        printf("else statement\n");
    }
}
```

<div class="codeblock-title">Output</div>

```text
before long jump
else statement
```

When `longjmp()` is called, execution returns to the matching `setjmp()`.

- The first time `setjmp(a)` is called, it returns 0
- When control returns there via `longjmp(a, 1)`, `setjmp(a)` returns 1

This behavior looks a little strange, but the essential idea is simple: `setjmp()` saves the current execution state, and `longjmp()` jumps back to it.

However, this does not automatically restore all program state. Global variables, for example, must be restored separately. This distinction is important to the way `comcom.h` works.

> **Alice**: If you go back with longjmp, doesn't everything go back to the way it was?
>
> **Bob**: What goes back is only "where execution continues from." Global variables stay just as they were overwritten.
>
> **Alice**: So you need somewhere to keep the values yourself.
>
> **Bob**: That's the `BS[]` coming up next. `try()` saves `E`, `T`, `I`, and `K`, and `back()` writes them back before doing the longjmp.

First, look at the definitions of `try()` and `ok()`.

<div class="codeblock-title">Definition of `try()` / `ok()`</div>

```c
#define try() save(),!setjmp(BS[B++].j)
#define ok() B--
```

These definitions introduce the backtracking stack, `BS[]`.

## The Backtracking Stack

The backtracking stack `BS[]` is an array used to save the information needed to return via `longjmp()`.

<div class="codeblock-title">Definition of the backtracking stack</div>

```c
struct {
    jmp_buf j;
    int e;
    int t;
    int i;
    int k;
} BS[BS_SIZE];
```

- `j` stores the execution environment for `setjmp()`
- `e`, `t`, `i`, and `k` store state that `jmp_buf` alone cannot restore

The fields `e` and `t` save the values of the global variables `E` and `T`, respectively. As we have seen, these variables mark the next available positions in `ES[]` and `TS[]`.

That leaves `i` and `k`.

## Global Variables `I` and `K`

The value saved in `i` is the global variable `I`. `I` is the current position in the input file.

First, `init()` reads the entire input file into `IB[]`. The function `fileInput()` then retrieves one character at a time from that buffer.

<div class="codeblock-title">comcom.h (simplified `fileInput`)</div>

```c
uint fileInput()
{
    return (uint)((I < maxI) ? IB[I ++] : EOF);
}
```

`I` is the position to be read next.

The other variable, `K`, is used by the following macro.

<div class="codeblock-title">comcom.h (macro `combine`)</div>

```c
#define combine() K=FALSE
```

This `K` is a flag used to temporarily disable whitespace skipping.

## Disabling Whitespace Skipping

In this system, whitespace characters in the input are skipped before each string in a syntax rule is matched. In other words, with the rule `PEN0 : THIS " is a " PEN`, the following two inputs are treated as equivalent:

```text
This is a pen
```

```text
   This is a      pen
```

However, only the whitespace before matching of each string begins is skipped. Whitespace inside a string is not skipped; it is matched as is, one character at a time. For that reason, you cannot freely add or remove whitespace just anywhere. A concrete example is shown after the explanation of `check()`.

By default, `K = TRUE`. Let us examine how `skipSpace()` behaves in this state.

<div class="codeblock-title">comcom.h (`skipSpace` function)</div>

```c
void skipSpace(byte s)
{
    uint c;
    if (!K) {
        K = TRUE;
        return;
    }
    while ((c = fileInput()) != EOF && (byte)c != s && isspace(c))
        ;
    if (c != EOF)
        -- I;
}
```

When `K = TRUE`, it skips whitespace and stops just before a non-whitespace character. However, if the comparison target character `s` is whitespace, it stops just before that whitespace.

The final `-- I` steps back by the one character that was read too far, the one that caused it to stop. If the end of the input has been reached, `fileInput()` does not advance `I`, so it does not step back.

The function that calls `skipSpace()` is `check()`.

<div class="codeblock-title">comcom.h (`check` function)</div>

```c
void check(const byte* s)
{
    skipSpace(*s);
    while (*s) {
        char c = fileInput();
        if (*s ++ != c)
            back();
    }
}
```

For example, if we call `check("This")`, then `skipSpace('T')` runs first. That means the whitespace at the start of the input is skipped, and the characters in `This` are compared one by one starting from the next character. If that character is not `T`, there is a mismatch at the first character.

The interesting case is something like `check(" is a ")`, where the comparison target itself begins with a space. In that case `skipSpace(' ')` is called, but because the target character is itself a space, that space is not skipped.

This is why strings containing spaces can still be handled correctly. In exchange, the number of spaces inside a string must match the input.

For example, let us trace what happens when `This   is a   pen` is given to `PEN0 : THIS " is a " PEN`.

1. `check("This")` in the super variable `THIS` matches `This` in the input. The remaining input becomes `   is a   pen`.
2. The next `check(" is a ")` calls `skipSpace(' ')`. The start of the remaining input is the same whitespace as the comparison target, so not even one character is skipped.
3. `" is a "` and `   is a   pen` are compared one character at a time from the start. The first characters are both spaces and match, but at the second character the comparison target is `i` while the input is a space, so they do not match, and a syntax error results.

On the other hand, the whitespace before `pen` is skipped, after matching of `" is a "` finishes, by the `skipSpace('p')` that `check("pen")` calls. So, as in the earlier `   This is a      pen`, it is fine to increase the whitespace before `This` and before `pen`.

Now consider the role of `K`. Calling `combine()` sets `K` to `FALSE`. During the next call to `check()`, `skipSpace()` restores `K` to `TRUE` and returns without skipping any whitespace. The effect therefore applies to just one call.

This matters when a string is compared one character at a time.

For example, in the self-definition discussed later, there are situations where we cannot write `check("This")`, and must instead use:

```c
check("T"); check("h"); check("i"); check("s");
```

If we leave it like that, whitespace is skipped for each `check()`, so both of the following inputs would match:

```text
This
```

```text
T h  i s
```

To prevent this, insert `combine()` between the character checks.

```c
check("T"); combine(); check("h"); combine(); check("i"); combine(); check("s");
```

Whitespace is now disallowed between `T`, `h`, `i`, and `s`, making this equivalent to `check("This")`.

With that mechanism in mind, look at a one-character-at-a-time comparison example.

<div class="codeblock-title">PEN1.def</div>

```c
START(PEN1)
PEN1 : A B C { call(1); call(2); call(3); }
;
A : "A" { print("a"); }
;
B : "B" { print("b"); }
;
C : "C" { print("c"); }
;
END
```

This outputs `abc` whether the input is `ABC` or `A B C`.

Now add `+`.

<div class="codeblock-title">PEN2.def</div>

```c
START(PEN2)
PEN2 : A+B+C { call(1); call(2); call(3); }
;
A : "A" { print("a"); }
;
B : "B" { print("b"); }
;
C : "C" { print("c"); }
;
END
```

This version outputs `abc` only for the input `ABC`. The input `A B C` causes an error.

If you compare the C source generated by `ccgen` for these two definitions, the only difference is whether `combine();` appears.

<table class="plain-table">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr>
<td>PEN1.c</td>
<td>PEN2.c</td>
</tr>
<tr>
<td markdown="1">

```c
#include "comcom.h"

void firstcall(int e) { _PEN1(e); }

void _PEN1(int e) {

{ _A(E); _B(E); _C(E); mknode(_f1);}

}

void _A(int e) {

{ check("A"); mknode(_f2);}

}

void _B(int e) {

{ check("B"); mknode(_f3);}

}

void _C(int e) {

{ check("C"); mknode(_f4);}

}

void _f1(int n, int a) {call(1);call(2);call(3);}

void _f2(int n, int a) {print("a");}

void _f3(int n, int a) {print("b");}

void _f4(int n, int a) {print("c");}
```

</td>
<td markdown="1">

```c
#include "comcom.h"

void firstcall(int e) { _PEN2(e); }

void _PEN2(int e) {

{ _A(E); combine(); _B(E); combine(); _C(E); mknode(_f1);}

}

void _A(int e) {

{ check("A"); mknode(_f2);}

}

void _B(int e) {

{ check("B"); mknode(_f3);}

}

void _C(int e) {

{ check("C"); mknode(_f4);}

}

void _f1(int n, int a) {call(1);call(2);call(3);}

void _f2(int n, int a) {print("a");}

void _f3(int n, int a) {print("b");}

void _f4(int n, int a) {print("c");}
```

</td>
</tr>
</tbody>
</table>

Thus, using `+` in a syntax rule causes `ccgen` to insert `combine();` into the generated C code. This makes consecutive matches occur without skipping whitespace between them.

## Backtracking

Next, let us look at backtracking. When `check()` finds a mismatch, it calls `back()`. This restores the state at the most recent branch point so that another alternative can be tried.

Start with an example.

<div class="codeblock-title">Sample code for understanding backtracking</div>

```c
#include "comcom.h"
int main()
{
    E=T=0;
    A(E);
    exec();
}
A(int e)
{
    if (try()) {
        check("a"); mknode(_f1); ok();
    } else if (try()) {
        check("b"); mknode(_f2); ok();
    } else {
        check("c"); mknode(_f3);
    }
}
_f1(int n, int a) { printf("This is a\n"); }
_f2(int n, int a) { printf("This is b\n"); }
_f3(int n, int a) { printf("This is c\n"); }
```

Here again are `try()` and `ok()`, along with a simplified `save()`.

<div class="codeblock-title">Definitions of `try()` / `ok()` and a simplified `save()`</div>

```c
#define try() save(),!setjmp((BS[B++].j))
#define ok() B--
void save()
{
    if (B >= BS_SIZE)
        abend("BS over");
    BS[B].e = E;
    BS[B].t = T;
    BS[B].i = I;
    BS[B].k = K;
    if (B >= maxB)
        maxB = B + 1;
}
```

`save()` is simple: it saves the current `E`, `T`, `I`, and `K` into `BS[]`.

`try()` saves these values and then calls `setjmp()`. On its initial call, `setjmp()` returns 0, so `!setjmp(...)` is true and execution enters the body of `if (try()) { ... }`.

If the input is `a`, then the first `check("a")` succeeds, `mknode(_f1)` runs, and finally `ok()` performs `B--`. That releases the backtracking stack entry reserved for that `try()`.

Now consider the case where the input is `b`.

The first `check("a")` fails, so `back()` is called.

<div class="codeblock-title">comcom.h (`back` function)</div>

```c
void back()
{
    if (--B < 0)
        abend("syntax");
    E = BS[B].e;
    T = BS[B].t;
    I = BS[B].i;
    K = BS[B].k;
    ++ cntB;
    longjmp(BS[B].j, 1);
}
```

`back()` restores the `E`, `T`, `I`, and `K` that were saved by the most recent `try()`, and then uses `longjmp()` to return to the corresponding `setjmp()`.

When execution returns through `longjmp()`, `setjmp()` returns 1, making `!setjmp(...)` false. The first `if (try())` condition is therefore false, and control moves to the next `else if (try())`.

There `check("b")` runs. This time it succeeds, so `_f2` is pushed into the parse tree `TS[]`.

This is how backtracking works: after a match fails, it restores the state saved at the most recent branch point so that another alternative can be tried. The macros `try()` and `ok()` work together with the function `back()` to provide this mechanism.

> **Alice**: When it fails, it goes back to the last fork in the road and tries the next alternative. It's a simpler mechanism than I expected.
>
> **Bob**: Yeah. But the alternatives are tried in the order they're written, and the first one that works is chosen. So the order you write them in matters.
>
> **Alice**: If you change the order, can the result change too?
>
> **Bob**: It can. That difference comes into play in a later chapter, when we put together the definition file.

## Other Functions and Macros: `print`, `genNum`, `spoolOpen`, `spoolClose`

Only a few functions and macros remain to be explained.

`print(...)` writes a string to the current output file. This is either the output file specified when running `ccgen` or a temporary file.

For convenience, let us call them:

- the specified output file: `OUTFILE` (the second argument to `ccgen`)
- the temporary file: `TMPFILE`

By default, the output destination is `OUTFILE`. When `spoolOpen()` is called, the destination switches to `TMPFILE`. When `spoolClose()` is called, it switches back to `OUTFILE`.

After all processing is complete, the contents of `TMPFILE` are appended to the end of `OUTFILE`, and then `TMPFILE` itself is deleted.

<div class="codeblock-title">Sample code</div>

```c
print("This is ");
spoolOpen();
print("---");
print("END!\n");
spoolClose();
print("a pen.\n");
```

<div class="codeblock-title">Output (`OUTFILE` contents)</div>

```text
This is a pen.
---END!
```

Next is `genNum()`.

<div class="codeblock-title">comcom.h (`genNum()` macro and `genNumber()` function)</div>

```c
#define genNum() genNumber(&a)
void genNumber(uint* d)
{
    static char s[6];
    if (*d == 0)
        *d = ++ D;
    sprintf(s, "%u", *d);
    print((byte*)s);
}
```

The macro `genNum()` expands to `genNumber(&a)`. `a` is a parameter of the function in which `genNum()` is written. `genNumber` receives its address as the formal parameter `d`, and if `a` is 0, it receives a new number from `D` and writes it into `a`. Subsequent calls reuse that same `a`.

Consider this example.

<div class="codeblock-title">Sample code</div>

```c
main(){ D=3; sample(0); }
sample(int a) { genNumber(&a); print("=");genNumber(&a); }
```

The output is:

```text
4=4
```

That is because the first `genNumber(&a)` sets `a` to 4, and the second call reuses that same 4.

It is important to distinguish two stages: `genNum()` as written in a definition file, and `genNum()` as executed by the generated C program.

When `genNum()` appears in a generation rule in the definition file, it is a pattern for `ccgen` to recognize, rather than a function to execute while reading that file. When `ccgen` recognizes this pattern, it copies the literal text `genNum();` into the generated C source.

Here is an example.

<div class="codeblock-title">SAMPLE1.def</div>

```c
START(SAMPLE1)
SAMPLE1 : "test" { genNum(); print("="); genNum(); }
;
END
```

The same distinction applies to the `+` in the earlier example. Neither `+` nor `genNum()` is executed directly while `ccgen` reads the definition file. Instead, each specifies code to include in the generated C source. They differ only in where they appear: `+` appears in syntax rules and produces `combine()`, while `genNum()` appears in generation rules and produces `genNum();`.

The C source emitted by `ccgen` looks like this:

<div class="codeblock-title">`SAMPLE1.c` generated by `ccgen`</div>

```c
#include "comcom.h"
void firstcall(int e) { _SAMPLE1(e); }
void _SAMPLE1(int e) {
    { check("test"); mknode(_f1);}
}
void _f1(int n, int a) {genNum();print("=");genNum();}
```

A generated `_fN` function is called from `exec()` if it is the root of the parse tree, and otherwise from its parent's `call(k)` via `call2`. In either case, 0 is passed as the second argument `a`. `_f1` in this example is the root, so it is called from `exec()` as `_f1(n, 0)`. Therefore, the first `genNum()` obtains a new number, and the second reuses it.

Since the initial state has `D = 0`, if the input is `test`, the output becomes `1=1`.

In short, each time a generation rule is executed, one number is assigned to it at the point of the first `genNum();`. All calls to `genNum();` within that execution always produce the same number, and never the same number as a `genNum();` in a different generation rule. Even the same generation rule, if executed again, receives a new number, because the second argument `a` starts from 0 again.

The same distinction applies to `print()`. A `print(...)` in a generation rule is not executed while `ccgen` reads the definition file. Instead, `ccgen` copies it directly into the generated C source. The call is executed later, when the generated C program runs using `comcom.h`.
