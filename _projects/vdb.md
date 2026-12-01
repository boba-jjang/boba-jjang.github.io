---
layout: page
title: VDB
description: Verifying that a diversified binary is functionally equivalent to the original.
importance: 4
category: research
---

{% include research-notice.liquid work="paper" bibtex="nfm2021-bibtex.txt" key="jang2021verification" %}

VDB, Verification of Diversified Binary, verifies the functional equivalence between an original binary and its diversified version. Code diversification modifies a binary to defend against code-reuse attacks, and VDB makes it possible to use an untrusted diversification tool and still know that the program does what it did before. It is the first contribution of my dissertation at Virginia Tech, published at NFM 2021.

<p class="research-facts" markdown="1">
**Target:** x86-64 binaries · **Built on:** Haskell, Z3, angr · **Code:** [ssrg-vt/NFM_2021](https://github.com/ssrg-vt/NFM_2021)
</p>

<p class="research-facts" markdown="1">
[The problem](#the-problem) · [The idea](#the-idea) · [How it is applied](#how-it-is-applied) · [Inside the checker](#inside-the-checker) · [When the binaries differ](#when-the-binaries-differ) · [What it showed](#what-it-showed)
</p>

## The problem

Code diversification techniques produce functionally equivalent yet different binaries from the same source code: they insert nops, reorder instructions, basic blocks and functions, and randomize the stack layout. Most work on them analyzes whether the technique improves security. Whether the diversified binary still does the same thing is taken on trust.

The two binaries cannot simply be compared, because they are different on purpose. Take this program:

```c
int main(int argc, char **argv) {
    int a = 0;
    if (a == 0) { foo(); } else { bar(); }
    return 0;
}
```

This is `main` in the original binary:

```nasm
main:
  push rbp
  mov  rbp, rsp
  sub  rsp, 0x30
  mov  dword ptr [rbp - 0x4], 0
  mov  dword ptr [rbp - 0x8], edi
  jne  .label_8
  call foo
  mov  qword ptr [rbp - 0x20], rax
  jmp  .label_9
.label_8:
  call bar
  mov  qword ptr [rbp - 0x28], rax
.label_9:
  xor  eax, eax
```

And this is the same code after diversification. The blocks are in a different order, three instructions that do nothing were inserted, and the local variables sit at different stack offsets:

```nasm
.label_11:
  nop                                  ; inserted
  call bar
  mov  qword ptr [rbp - 0x28], rax
.label_5:
  xor  eax, eax
  ...
main:
  push rbp
  mov  rbp, rsp
  mov  rbp, rbp                        ; inserted
  sub  rsp, 0x30
  mov  dword ptr [rbp - 0x14], 0       ; a different stack offset
  mov  dword ptr [rbp - 0x04], edi     ; a different stack offset
  jne  .label_11
  lea  rdi, [rdi]                      ; inserted
  call foo
  mov  qword ptr [rbp - 0x20], rax
  jmp  .label_5
```

## The idea

VDB treats each binary as a transition system and checks whether the two are stuttering bisimilar. Every step of one that changes the observable state must be matched by the other, and steps that change nothing observable, such as an inserted nop, are allowed in between.

1. **Disassemble.** Both binaries are disassembled and symbolized, so that concrete addresses become labels.
2. **Build the graphs.** One control-flow graph is constructed for each text section of each binary.
3. **Normalize the local variables.** Stack offsets are expressed relative to the initial stack pointer, so that a variable can be related to its counterpart at a different offset.
4. **Check.** The graphs are compared block by block with symbolic execution, and VDB either establishes the relation or reports a counterexample.

For the two listings above, this is what VDB reports:

```text
Label relationship:
label_8 <-> label_11
label_9 <-> label_5

Local variable relationship (symbolic):
[rsp0 - 28, 4] <-> {[rsp0 - 32, 4], [rsp0 - 28, 4]}
[rsp0 - 16, 4] <-> {[rsp0 - 12, 4]}
[rsp0 - 12, 4] <-> {[rsp0 - 32, 4], [rsp0 - 28, 4]}

Successful check!
Relevant vanilla text sections: 3
Success: 3 text sections
```

The label relationship is the picture below. Each line joins two blocks that VDB proved equivalent, and the inserted instructions are the steps it is allowed to skip.

{% include diagram.liquid
  path="vdb/relation"
  width="560"
  alt="Four blocks of main in the original binary, each joined by a line to its counterpart in the diversified binary: the entry block, the call to foo, the call to bar under label 8 or label 11, and the return under label 9 or label 5. The diversified blocks contain the inserted instructions mov rbp rbp, lea rdi rdi, and nop."
  caption="Blocks of main in the two binaries. A plus sign marks an inserted instruction."
%}

## How it is applied

VDB takes the two binaries and nothing else: it does not need the source code. It uses Ramblr, a part of angr, for disassembly and symbolization, and Z3 to decide the comparisons.

{% include diagram.liquid
  path="vdb/pipeline"
  width="460"
  alt="The original binary and the diversified binary go through disassembly and symbolization, control-flow graph construction, local variable normalization and the stuttering bisimulation check, for each text section. The result is either that the two are functionally equivalent or a counterexample naming the text section and lines that differ."
  caption="Blue marks VDB's own stages. Grey marks the two binaries. Red marks a reported difference."
%}

The tool is a Haskell program with a menu for choosing the diversification tool and the binary:

```sh
stack build                                              # the Haskell dependencies
stack ghc -- -Wno-warn-partial-type-signatures main.hs   # builds ./main
bash exec.bash                                           # choose nop, ccr, stack or micro
```

## Inside the checker

The checker is about 5,500 lines of Haskell. Symbolic execution turns every basic block into a symbolic state: what the block leaves in each register, memory region and flag, written as an expression over the values it started with.

```haskell
data Expr =
    E_reg Register
  | E_flg Flag
  | E_val Word64 Int
  | E_var String ExprSize
  | E_app ExprF [Expr]       -- an operation applied to expressions
  | E_deref Expr Int         -- a read of memory: an address and a size
  | E_ite Expr Expr Expr     -- if then else

data SState = SState {
    regs  :: M.Map Register Expr,
    mem   :: M.Map (Expr,Int) Expr,
    flags :: M.Map Flag Expr,
    ...
  }
```

The `[rsp0 - 28, 4]` in the report above is one key of `mem`: an address expression and a size. Because every address is relative to the initial stack pointer, a local variable can be matched with its counterpart even after the stack layout was shuffled.

The stuttering in stuttering bisimulation is one small function. A block is a skip if it writes no memory, and no register other than the instruction pointer. An inserted `nop`, `mov rbp, rbp` or `lea rdi, [rdi]` is exactly that:

```haskell
is_skip bm n =
  let ss = symbs bm M.! n
      m  = mem ss
      r  = regs ss in
    M.size (M.filterWithKey is_not_trivial_mem m) == 0
      && M.size (M.filterWithKey is_not_trivial_reg $ M.delete RIP r) == 0
 where
  is_not_trivial_mem (a,s) e = e /= E_deref a s
  is_not_trivial_reg reg val = val /= E_reg reg
```

The check itself walks the two control-flow graphs together. If two blocks behave the same, both sides step to their children. If they do not, the diversified side may step alone, but only over a skip. Condensed from the source:

```haskell
check' n m = do
  same <- same_behavior c n m
  if same then do
    modify (add_to_visited [n] [m])
    check_children (edges a M.! n) (edges b M.! m)    -- both sides step
  else do
    when (not $ is_skip b m) $
      fail $ "Nodes " ++ print_node a n ++ " and " ++ print_node b m ++ " are different."
    modify (add_to_visited [] [m])
    let [(child, _)] = edges b M.! m
    check' n child                                    -- only the diversified side steps
```

## When the binaries differ

To see what a failure looks like, we introduced bugs by hand. In this one, two jump targets in the `getword` function of `wc` were swapped in the diversified binary:

```nasm
; original                     ; with the bug
  cmp eax, 0x0                   cmp eax, 0x0
  je  0x4008c2                   je  0x4008c2
  ...                            ...
  jmp 0x4008ca                   jmp 0x400a23     ; the two targets are swapped
  ...                            ...
  jmp 0x400a23                   jmp 0x4008ca
```

VDB stops at the first pair of blocks that it cannot relate and names them. The second line comes from the `fail` above:

```text
Register or Memory is not compatible
Nodes .label_10 -> .label_10 and .label_9 -> getword_167 are different.
```

## What it showed

VDB was applied to the GNU Coreutils 8.31 binaries, diversified by three tools: nop insertion, Compiler-assisted Code Randomization, and stack shuffling. It proved the functional equivalence of 85,315 functions, and it reported a counterexample for every bug we introduced by hand.

The formal definitions and the evaluation are in Chapters 4–6 of my dissertation: [VDB: Verification of Code Diversification Techniques](https://vtechworks.lib.vt.edu/server/api/core/bitstreams/de177382-d986-4482-afd6-7721056d048e/content#page=52). The paper is listed under [publications](/publications/).
