---
title: "Understanding CompilerCompiler"
description: "A line-by-line guide to a small, self-defining compiler-compiler, covering parsing, backtracking, code generation, and the curious loop of a system that describes itself."
keywords: "compiler-compiler, parser generator, yacc, bison, recursive descent parsing, lexer, tokenizer, BNF, formal grammar, parsing, backtracking, production rules, code generation, self-defining compiler, metacompiler, compiler from scratch, how compilers work, language implementation, programming languages tutorial, comcom, PEN.c, open source documentation, GitHub Pages"
permalink: /
---

![](docs/images/top.jpg)

# Understanding CompilerCompiler

**For the best reading experience, view the documentation on GitHub Pages:** <https://t-ishii66.github.io/Understanding-CompilerCompiler/>

> Write down the grammar of a language, and you get a compiler for that language. Then, as the final step, describe the system itself using its own grammar, and rebuild it from that description.

That is what a **compiler-compiler** does. yacc and bison are well-known practical examples. This site explores **a much smaller, self-defining compiler-compiler**, following it **line by line** to understand how it works from the inside.

<!-- SEO intro added by setup-github-pages; review and adjust -->

This **introduction to compiler-compilers** is for anyone who wants to **build their own compiler**, understand how **lexical analysis, parsing, and code generation** fit together, or explore **self-definition** and **metacompilers** through a small, concrete example. It covers **recursive descent parsing**, **BNF and formal grammars**, **backtracking**, **production rules**, **output control**, and finally **self-definition**, in which the system describes itself. No special background is required beyond basic C syntax and an understanding of program flow.

<!-- /SEO intro -->

By the end, you will have read through the complete source code of a real, small, self-defining compiler-compiler and understood what each line does. The most interesting part comes at the end, when the system **describes its own grammar using that same grammar, then regenerates itself from the description**.

日本語版は [README-jp.md](./README-jp.md) を参照してください。

## Source code

The source code for the compiler-compiler explained on this site is available in a separate repository: <https://github.com/t-ishii66/CompilerCompiler>.

## Chapters

1. [A Compiler-Compiler from Scratch](./docs/en/CCDOC.md)
2. [Structure of the Generated File](./docs/en/CCDOC2.md)
3. [Understanding comcom.h](./docs/en/CCDOC3.md)
4. [Understanding the Big Picture of PEN.c](./docs/en/CCDOC4.md)
5. [Appendix](./docs/en/CCDOC5.md)

## Notes

- This site is published with GitHub Pages.
- The documentation source files are maintained in this Git repository.

## Credits

- Author: t-ishii66
- Technical review: GPT 6.1 Sol, Claude Code 5.5
- English translation: GPT 6.1 Sol, Claude Code 5.5, t-ishii66
- Published: 2026/12/27
- Version: 1.1.0

Copyright(C) 2026 t-ishii66. All rights reserved.
