---
layout: page
title: XFI
description: Software fault isolation for x86-64 by rewriting assembly, and XFFI, its function-level follow-on.
importance: 3
category: research
---

{% include research-notice.liquid %}

XFI, x86-based Fault Isolation, is a process-level software fault isolation (SFI) system for x86-64. It enforces data-access and control-flow policies by rewriting assembly code, without invasive modifications to the compiler toolchain. It is the final contribution of my dissertation at Virginia Tech. XFFI is the follow-on that moves the boundary from the process to the function.

<p class="research-facts" markdown="1">
**Target:** C programs on x86-64 Linux · **Built on:** musl, Binary Ninja
</p>

<p class="research-facts" markdown="1">
[The problem](#the-problem) · [The idea](#the-idea) · [How it is applied](#how-it-is-applied) · [What changes in the program](#what-changes-in-the-program) · [From the process to the function](#from-the-process-to-the-function) · [What it showed](#what-it-showed)
</p>

## The problem

SFI instruments checks at potentially dangerous instructions, memory accesses and control-flow transfers, so that a process stays within its own protection domain. On x86-64 this has been costly to build. Instructions vary in length, so earlier systems relied on nop padding, segmented memory, or a heavily altered compiler toolchain.

Three kinds of instruction matter. Take a program that keeps a function pointer in a global and calls through it:

```c
void (*func_ptr)(void);      // a global, in the program's data

int main(void) {
    func_ptr = target;       // a store to memory
    func_ptr();              // a load from memory, then an indirect call
    return 0;                // a return
}
```

<!-- Rouge has no AT&T assembly lexer. The assembly blocks use "sh" so that the # comments are dimmed. -->

The compiler emits it as:

```sh
movq    %rax, func_ptr(%rip)        # store
movq    func_ptr(%rip), %rdx        # load
call    *%rdx                       # indirect call
ret                                 # return
```

If an attacker corrupts `func_ptr`, the call goes wherever the attacker chooses. Nothing keeps the store, the load, or the call inside the program.

## The idea

XFI gives the process a sandbox and puts a guard on each of those instructions:

1. **Data access.** Every load and store is rebased into the sandbox.
2. **Control flow.** Every indirect call, jump, and return is checked before it happens.
3. **No compiler changes.** Both are done by rewriting the assembly that the compiler emitted.

The data-access guard is one subtraction and one addition:

```c
offset  = address - aslr_base;     // where the data sits within the program
sandbox = xfi_base + offset;       // the same place, inside the sandbox
```

For the load of `func_ptr`:

{% include diagram.liquid
  path="xfi/data-guard"
  width="480"
  alt="The address the instruction asks for, func_ptr relative to the instruction pointer, has the ASLR base of the program subtracted from it to give a static offset. The XFI base of the process, kept in the gs register, is added to that offset to give the address of the same data inside the sandbox."
  caption="The data-access guard. Blue marks what XFI adds."
%}

The control-flow guard uses the same offset, and compares it with the end of the program's code:

```c
offset = target - aslr_base;
if (offset >= text_end)            // the target is outside the program's code
    int3;                          // trap: policy violation
```

{% include diagram.liquid
  path="xfi/flow-guard"
  width="380"
  alt="The target of an indirect call, jump or return has the ASLR base subtracted from it. If the resulting offset is below the end of the text section, the transfer proceeds. Otherwise the program traps with int3."
  caption="The control-flow guard. A return has one more check: XFI keeps each caller's return address in a scratchpad, and a return that matches it is allowed."
%}

## How it is applied

XFI compiles the program with musl, analyzes the object file with Binary Ninja to find its data sections and symbols, and rewrites the assembly. Two small pieces run with the program: startup code that records the ASLR base and sets up the return address scratchpad, and a preloaded library that creates the sandbox and stores its base in `%gs`.

{% include diagram.liquid
  path="xfi/pipeline"
  width="520"
  alt="The source code is compiled with musl-gcc into an object file and an assembly file. XFI's section offset analysis reads the object file, and its assembly rewriter uses that result to rewrite the assembly into the rewritten binary. At run time the binary starts with modified startup code, which records the ASLR base and the return address scratchpad, and a preloaded library, which creates the sandbox and sets the gs register."
  caption="Blue marks XFI's own stages and runtime. Grey marks the program's files."
%}

Applying it to a program takes one script, after a one-time setup:

```sh
bash prepare.sh                                    # build musl with the modified startup code
bash xfi.sh data_6                                 # choose Build, then Rewrite
cd result/data_6 && make all && make data_6.new    # the sandbox library and the rewritten binary
cd output && bash run.sh data_6 dynamic            # run it inside the sandbox
```

## What changes in the program

The developer writes nothing extra. The instructions from the example become:

```sh
main:
    store_scratchpad                             # remember the caller's return address
    ...
    mov_store_xfi   func_ptr(%rip), %rax, 64     # the store, rebased into the sandbox
    mov_load_xfi    func_ptr(%rip), %rdx, 64     # the load, rebased into the sandbox
    ctrl_flow_xfi   %rdx, 0                      # guard: is the target inside the code?
    call    *%rdx
    ...
    load_scratchpad
    ret_xfi                                      # guard: is the return address valid?
    ret
```

A data access is replaced by its macro, and a control-flow transfer keeps its instruction and gains a guard in front of it. This is the load, shown for the 64-bit case. Its steps are the ones in the figure above.

```sh
.macro mov_load_xfi addr, op, value
    rdgsbase %r15                        # the XFI base of this process
    andq    mask(%rip), %r15
    leaq    \addr, %r14                  # the address the instruction asked for
    movq    base_address(%rip), %r13     # the ASLR base
    subq    %r13, %r14                   # the static offset
    addq    %r15, %r14                   # the address inside the sandbox
    movq    (%r14), \op                  # the load itself
.endm
```

## From the process to the function

XFI isolates a process as a whole. XFFI, x86-based Function Fault Isolation, is an early prototype of the next step: isolating each function. It adds a DWARF analysis to find every function's local variables, and gives each function its own compartment for them.

The load macro shows the difference. It no longer rebases a global. It reads a local variable at an offset from the base of its function's compartment:

```sh
.macro fun_mov_load_xfi op, value, offset, base
    movq \base, %r13                 # the base of this function's compartment
    movq \offset(%r13), \op          # the local variable inside it
.endm
```

{% include diagram.liquid
  path="xfi/levels"
  alt="Two panels. XFI keeps the globals of the whole program in one sandbox. XFFI gives each function, such as main, foo and bar, its own compartment for its local variables."
  caption="Process-level isolation in XFI, and function-level isolation in XFFI."
%}

## What it showed

XFI was evaluated on GNU Coreutils programs and two small web servers. On the Coreutils programs the average runtime overhead is 22.48%, and the binaries grow by 2.65% on average.

The evaluation and the limitations are in Chapters 15–17 of my dissertation: [XFI: x86-based Fault Isolation](https://vtechworks.lib.vt.edu/server/api/core/bitstreams/de177382-d986-4482-afd6-7721056d048e/content#page=135).
