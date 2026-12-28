---
title: "A Compiler-Compiler from Scratch"
description: "Learn how to build a compiler-compiler from scratch, with concrete code examples that explain each step from grammar definitions to code generation."
lang: en
---

# A Compiler-Compiler from Scratch

![](../images/concept-01-compiler-compiler.jpg)

"Compiler-compiler" is not a typo. The term refers to a system that generates compilers; yacc and bison are well-known examples.

This guide explores how to build a small compiler-compiler and then define that system using its own grammar. This is the mechanism of self-definition.

The approach may seem a little roundabout at first, but the overall picture will become clear as you work through the examples. For now, focus on the overall flow without getting caught up in the details.

> **Alice**: A compiler that makes compilers? What's that even good for?
>
> **Bob**: yacc and bison are examples. You write a grammar, and it gives you a program that parses that grammar.
>
> **Alice**: And in this book, we build one ourselves, right?
>
> **Bob**: Not just that. At the end, we write the compiler-compiler itself in its own grammar and have it spit out its own source code. It builds itself.
>
> **Alice**: Sounds like a chicken-and-egg story.
>
> **Bob**: You do need to have the first one ready, though. If the source it spits out doesn't differ from the original by a single character, it worked.

# Goal

The compiler-compiler discussed here is written in C. Its source file is `t3.out.c`, and we will call the executable built from it `ccgen`.

`ccgen` takes a definition file as input and emits C source code that behaves according to that definition. If you feed it `example.def`, it generates `example.c`.

Now suppose we prepare a definition file called `t0.def` and give it to `ccgen`, producing `t4.out.c`. If `t4.out.c` is identical to `t3.out.c`, then `t0.def` defines `ccgen` itself.

The main goal of this guide is to understand how this self-definition file, `t0.def`, works.

# This is a pen

Let us begin with a program that behaves as follows.

- If the input is `This is a pen`, it outputs `I am a boy. F-1 is Formula 1`
- If the input is `It is a ball pencil`, it outputs `It is a ball`

The sentences themselves have no particular significance. What matters here is how the program processes the input to produce the output.

<table class="plain-table">
  <thead>
    <tr>
      <th>Input file contents</th>
      <th>Output file contents</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>This is a pen</td>
      <td>I am a boy. F-1 is Formula 1</td>
    </tr>
  </tbody>
</table>

<table class="plain-table">
  <thead>
    <tr>
      <th>Input file contents</th>
      <th>Output file contents</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>It is a ball pencil</td>
      <td>It is a ball</td>
    </tr>
  </tbody>
</table>


Written directly in C, it would look something like this.

<div class="codeblock-title">sample.c</div>

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
int main(int argc, char* argv[])
{
    char buf[256];
    int fd, fd2, ret;
    fd = open(argv[1], O_RDONLY);
    fd2 = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC, 0644);
    ret = read(fd, buf, sizeof(buf) - 1);
    buf[ret] = '\0';
    if (strstr(buf, "This is a pen") != NULL)
        write(fd2, "I am a boy. F-1 is Formula 1", 28);
    else if (strstr(buf, "It is a ball pencil") != NULL)
        write(fd2, "It is a ball", 12);
    else
        printf("syntax error\n");
    close(fd);
    close(fd2);
    return 0;
}
```

`strstr(s1, s2)` checks whether string `s2` occurs inside string `s1`. The length passed to `read()` is `sizeof(buf) - 1` so that one byte is left for writing the terminating character `'\0'` at the end. Error handling, such as for when a file cannot be opened, is omitted here so we can stay focused on the main topic.

Compile this program into `sample.exe`, and put the following into the input file `pen.txt`.

<table class="plain-table">
  <thead>
    <tr>
      <th>pen.txt (input file)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>This is a pen</td>
    </tr>
  </tbody>
</table>

Run it like this.

```bash
$ gcc -o sample.exe sample.c
$ ./sample.exe pen.txt penout.txt
```

That produces `penout.txt`.

<table class="plain-table">
  <thead>
    <tr>
      <th>penout.txt (output file)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>I am a boy. F-1 is Formula 1</td>
    </tr>
  </tbody>
</table>

Up to this point, it is just an ordinary C program.

Next, let us use a compiler-compiler to create a program that does the same thing.

```bash
# Fetch the source from GitHub
$ git clone https://github.com/t-ishii66/CompilerCompiler.git

# Compile
$ cd CompilerCompiler
$ gcc t3.out.c -Wno-pointer-sign -o ccgen
```

> **Note**: This runs in Linux environments such as Ubuntu 24. If you are using Xcode on macOS, install the Command Line Tools first.

`t3.out.c` is the source code for the compiler-compiler itself, and `ccgen` is its executable.

We will give `ccgen` a definition file called `PEN.def` that handles the same two inputs as the earlier `sample.c`. For now, just look at the structure of `PEN.def`; you do not need to understand it yet.

<div class="codeblock-title">PEN.def</div>

```c
START(PEN0)
PEN0 : THIS " is a " PEN {
                   call(1);
                   print("a");
                   call(2);
                   }
;

THIS : "This" { print("I am "); }
     | "It" { print("It is "); }
;

PEN : "pen" { print(" boy. F-");
              genNum();
              <<
                  print(" is Formula ");
                  genNum();
              >>
            }
    | "ba"+"l"+"l" "pencil" { print(" ball");}
;

END
```

When `PEN.def` is given to `ccgen`, it generates `PEN.c`. Compile that into `PEN.exe`, and you obtain a program that outputs `I am a boy. F-1 is Formula 1` when given `This is a pen`.

```bash
# Compile and run
$ ./ccgen PEN.def PEN.c
$ gcc -o PEN.exe PEN.c
$ ./PEN.exe pen.txt penout.txt
```

<table class="plain-table">
  <thead>
    <tr>
      <th>Input file contents (pen.txt)</th>
      <th>Output file contents (penout.txt)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>This is a pen</td>
      <td>I am a boy. F-1 is Formula 1</td>
    </tr>
  </tbody>
</table>

<table class="plain-table">
  <thead>
    <tr>
      <th>Input file contents (pen.txt)</th>
      <th>Output file contents (penout.txt)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>It is a ball pencil</td>
      <td>It is a ball</td>
    </tr>
  </tbody>
</table>

By this point, it should be clear that the compiler-compiler is a tool that produces C source code from a definition.

# Definition Files

Now let us inspect the contents of `PEN.def`.

Its outer structure is this.

```text
START(PEN0) ... END
```

Begin with `START`, followed by the language name in parentheses—`PEN0` in this example. End the file with `END`.

Between `START(PEN0)` and `END`, we place definitions of the following form.

```text
meta-variable : definition body
;
```

The meta-variable appears to the left of the colon `:`, and its definition appears to the right. A semicolon `;` marks the end of the definition. The right-hand side can contain multiple alternatives separated by `|`, which means OR.

In `PEN.def`, three meta-variables are defined: `PEN0`, `THIS`, and `PEN`.

The basic form is:

```c
meta-variable A : syntax rule { generation rule } ;

meta-variable B : syntax rule 1 { generation rule 1 }
                | syntax rule 2 { generation rule 2 }
                | syntax rule 3 { generation rule 3 }
;
```

We will treat each `syntax rule { generation rule }` pair as a single unit and, for convenience, call it a syntax-generation set.

- Syntax rule: a pattern used to match the input string
- Generation rule: the actions to execute when that syntax rule matches

Ultimately, generation rules write to the current output file, a concept explained later. Multiple syntax-generation sets can be listed as alternatives separated by `|`.

For the moment, set the generation rules aside and look only at the syntax rules.

<div class="codeblock-title">PEN.def (syntax rules only)</div>

```c
START(PEN0)
PEN0 : THIS " is a " PEN
;
THIS : "This"
     | "It"
;
PEN : "pen"
    | "ba"+"l"+"l" "pencil"
;
END
```

Writing `START(PEN0)` means that matching against the input begins from `PEN0`.

<div class="codeblock-title">Definition of `PEN0`</div>

```c
PEN0 : THIS " is a " PEN
;
```

On the right-hand side, `" is a "` is a string literal, while `THIS` and `PEN` are meta-variables.

In other words, `PEN0` accepts input consisting of the pattern defined by `THIS`, followed by the string `" is a "`, followed by the pattern defined by `PEN`.

Next, consider `THIS`.

```c
THIS : "This"
     | "It"
;
```

Because of `|`, this matches either `This` or `It`. So at this stage `PEN0` accepts input that begins with either `This is a ...` or `It is a ...`.

Now look at `PEN`.

```c
PEN : "pen"
    | "ba"+"l"+"l" "pencil"
;
```

The alternatives here are `pen`, or `ba+l+l pencil`.

`+` means "do not allow spaces between these strings". For example, `"ba"+"l"` fails if there is whitespace between `ba` and `l`.

To see the difference, consider the following inputs, all of which match `"ba" "l"`:

```text
bal
ba l
ba     l
```

By contrast, `"ba"+"l"` matches only `bal`.

Thus, `"ba"+"l"+"l"` is effectively the same as `"ball"`. We have deliberately split it up here to demonstrate what `+` does.

Similarly, `"ball" "pencil"` allows whitespace between the two words but does not require it. Whitespace is not allowed within either word. Writing `"ball pencil"` as a single string literal, however, requires exactly one space between the words.

These rules allow `PEN0` to process inputs such as `This is a pen` and `It is a ball pencil`. As far as syntax is concerned, this follows the same idea as the original `sample.c`.

## Generation Rules

Next come the generation rules. Start with `PEN0`.

<div class="codeblock-title">Syntax rule and generation rule of `PEN0`</div>

```c
PEN0 : THIS " is a " PEN {
    call(1);
    print("a");
    call(2);
}
;
```

`call(1);` corresponds to `THIS`, and `call(2);` corresponds to `PEN`. The instruction `call(n)` executes the generation rule for the nth meta-variable in the associated syntax rule.

The `print("a");` in the middle writes the string `a` to the output file.

So the generation rule of `PEN0` behaves in this order:

```text
1. Execute the generation rule of THIS
2. Output "a"
3. Execute the generation rule of PEN
```

For `THIS`, we have:

```c
THIS : "This" { print("I am "); }
     | "It" { print("It is "); }
;
```

If the input is `This`, it outputs `I am `. If the input is `It`, it outputs `It is `.

Finally, look at `PEN`.

```c
PEN : "pen" { print(" boy. F-");
              genNum();
              <<
                  print(" is Formula ");
                  genNum();
              >>
            }
    | "ba"+"l"+"l" "pencil" { print(" ball");}
;
```

`PEN` has two syntax-generation sets.

If the input is `It is a ball pencil`, the prefix `It is a ` has already been handled by the first half of `PEN0`. The remaining `ball pencil` matches `"ba"+"l"+"l" "pencil"` in `PEN`, and then the generation rule `print(" ball");` runs. So the final output is `It is a ball`.

Now consider the input `This is a pen`. In this case, the generation rule for `PEN` is:

```c
print(" boy. F-");
genNum();
<<
    print(" is Formula ");
    genNum();
>>
```

First, `print(" boy. F-");` outputs ` boy. F-`.

The instruction `genNum();` generates a number as a string. During a single execution of one generation rule, the same number is used no matter how many times `genNum();` is written. So both calls to `genNum();` in this `PEN` rule produce the same value.

Numbers are issued in order starting from 1. In this example, the first number issued is used, so `genNum();` produces 1. If `genNum();` is later executed in another rule, the next number, 2, is issued. If the same rule is executed again, it also gets a new number.

In effect, this behaves like:

```c
print(" boy. F-");
print("1");
<<
    print(" is Formula ");
    print("1");
>>
```

Finally, `<< ... >>` arranges for the output produced inside it to be appended to the end of the output file once the rest of the output is complete.

In this example, ` boy. F-1` is produced first, and then ` is Formula 1` is appended at the end.

Putting everything together, the whole behavior is:

<table class="plain-table">
  <thead>
    <tr>
      <th>Input file contents</th>
      <th>Output file contents</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>This is a pen</td>
      <td>I am a boy. F-1 is Formula 1</td>
    </tr>
    <tr>
      <td>It is a ball pencil</td>
      <td>It is a ball</td>
    </tr>
  </tbody>
</table>

Let us check this using the compiler-compiler.

```bash
$ ./ccgen PEN.def PEN.c
```

This generates `PEN.c`. `PEN.c` is a C program that parses the input string and outputs the result.

Since `ccgen` generates that `PEN.c`, it is called a compiler-compiler: a compiler that creates compilers.

> **Alice**: So PEN.def becomes PEN.c, and compiling that with gcc gives PEN.exe. Is ccgen different from a C compiler?
>
> **Bob**: ccgen only goes as far as the C source. Turning that into something you can run is gcc's job.
>
> **Alice**: So ccgen is the one that reads a grammar and writes the C source for you.
>
> **Bob**: Right. And that source goes on to process yet another program, which is why it's "a compiler that creates compilers."

<table class="plain-table">
<colgroup>
<col style="width: 49%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr>
<td>PEN.def</td>
<td>PEN.c</td>
</tr>
<tr>
<td markdown="1">

```c
START(PEN0)
PEN0 : THIS " is a " PEN {
                         call(1);
                         print("a");
                         call(2);
                         }
;
THIS : "This" {print("I am ");}
     | "It" {print("It is ");}
;
PEN : "pen" {print(" boy. F-");
             genNum();
             <<
                print(" is Formula ");
                genNum();
             >>
            }
    | "ba"+"l"+"l" "pencil"
            { print(" ball");}
;
END
```

</td>
<td markdown="1">

```c
#include "comcom.h"
void firstcall(int e) { _PEN0(e); }

void _PEN0(int e)
{
    _THIS(E);
    check(" is a ");
    _PEN(E);
    mknode(_f1);
}

void _THIS(int e)
{
    if (try()) {
        check("This");
        mknode(_f2);
        ok();
    } else {
        check("It");
        mknode(_f3);
    }
}

void _PEN(int e)
{
    if (try()) {
        check("pen");
        mknode(_f4);
        ok();
    } else {
        check("ba");
        combine();
        check("l");
        combine();
        check("l");
        check("pencil");
        mknode(_f5);
    }
}

void _f1(int n, int a)
{
    call(1);
    print("a");
    call(2);
}

void _f2(int n, int a) { print("I am "); }

void _f3(int n, int a) { print("It is "); }

void _f4(int n, int a)
{
    print(" boy. F-");
    genNum();
    spoolOpen();
    print(" is Formula ");
    genNum();
    spoolClose();
}

void _f5(int n, int a) { print(" ball"); }
```

</td>
</tr>
</tbody>
</table>

Compile `PEN.c` to build `PEN.exe`.

```bash
$ gcc -o PEN.exe PEN.c
```

Then give it the same `pen.txt` as input and verify that it produces the same output as `sample.exe`. Let the output file be `penout2.txt`.

```bash
$ ./PEN.exe pen.txt penout2.txt
```

If you get the expected output, the `PEN.c` generated from `PEN.def` is doing what we intended.

What we really want to understand, though, is why it works this way. Judging by their output, `sample.c` and `PEN.c` do almost the same thing. The internal structure of `PEN.c`, however, is difficult to understand at first glance.

To understand the compiler-compiler, we need to follow what the generated `PEN.c` actually does. The next chapter examines its internals in detail.
