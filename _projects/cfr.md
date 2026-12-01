---
layout: page
title: CFR
description: Control-flow Restriction, a binary-level deny list policy against control-flow hijacking.
importance: 5
category: research
---

{% include research-notice.liquid %}

CFR, Control-flow Restriction, is a binary-level control-flow policy based on a deny list. It restricts indirect control transfers so that they cannot land where an attacker needs them to, and it works on the binary alone: it requires neither source code nor special hardware support. It is the second contribution of my dissertation at Virginia Tech.

<p class="research-facts" markdown="1">
**Target:** x86-64 ELF binaries, including commercial off-the-shelf applications · **Built on:** Ropper, Binary Ninja, e9patch
</p>

<p class="research-facts" markdown="1">
[The problem](#the-problem) · [The idea](#the-idea) · [How it is applied](#how-it-is-applied) · [What changes in the binary](#what-changes-in-the-binary) · [What it showed](#what-it-showed)
</p>

## The problem

A control-flow hijacking attack redirects an indirect control transfer, such as a return or a call through a pointer, to a place the program never meant to go. Take this code:

```c
int win(int input) {
    if (input == 0x1337) { system("/bin/sh"); }
    return 0;
}

int vuln() {
    char buf[32];
    printf("Input : ");
    gets(buf);                 // no bounds check: the return address can be overwritten
    return 0;
}
```

An attacker who overflows `buf` controls where `vuln` returns. In a code-reuse attack the return goes to a gadget, a short sequence of instructions already in the binary that ends in another indirect transfer. Gadgets are chained to do what the attacker wants, without injecting any code. This binary has many of them, such as:

```text
0x101a: ret
0x12c3: pop rdi; ret
```

Control-flow integrity (CFI) defends by allowing only the transfers in the program's control-flow graph. From a binary alone that graph is hard to recover precisely, and existing binary-level solutions are slow or rely on hardware support.

## The idea

CFR looks at the binary the way an adversary does. Instead of working out everywhere a transfer may go, it finds the places an attack needs and denies those:

1. **Find.** Search the binary for gadgets and collect their addresses in a deny list.
2. **Pack.** Pack the list into a bit array, so that looking an address up is a single read.
3. **Refine.** A gadget's address can also be a legal target, such as the entry of a function. Metadata about the binary and a queue of return addresses tell the two apart.
4. **Rewrite.** Rewrite the binary so that every indirect call, jump, and return checks its target first.

The first three steps turn the binary into a byte array. Packing gives every address one bit, so for the gadget at `0x12c3`:

```text
0x12c3: pop rdi; ret     ->  bit 4803 is set
0x12dd  (last gadget)    ->  bit 4829, the end of the array
byte_arr[] = {0x00, ..., 0x00, 0x01}
```

{% include diagram.liquid
  path="cfr/overview"
  alt="An overview in five parts, left to right. The binary. Step one, a table of the gadgets found in it: 0x101a ret, 0x12c3 pop rdi ret, and so on up to the last gadget at 0x12dd. Step two, the bit array with one bit for each address: bit 4803 is set in the row for bits 4800 to 4807, and bit 4829 is set in the last row, which is padded with two bits. Step three, the bits stored as the byte array. Finally the CFR binary, which the byte array feeds and which the original binary reaches through binary rewriting."
  caption="CFR at a glance. Red marks a gadget and its bit, blue what CFR adds. Bits are numbered from zero, and the array is padded to a whole number of bytes."
%}

The check that runs before each indirect transfer reads that array once. In outline:

```c
gadget_chk = 0;
if (ICT_target < highest_deny_address)                    // otherwise it cannot be on the list
    gadget_chk = readBitArr(byte_arr[idx], bit);          // one read of the deny list

if (gadget_chk == 1) {                                    // flagged: is it a legal target anyway?
    if (ICT_type == "ret"  && RAQ_front() == ICT_target)      gadget_chk = 0;
    if (ICT_type == "call" && entries(ICT_target))            gadget_chk = 0;
    if (ICT_type == "jmp"  && ind_jmp_targets(ICT_target))    gadget_chk = 0;
}

if (gadget_chk == 1) { asm volatile ("int3"); }           // restricted
```

{% include diagram.liquid
  path="cfr/check"
  width="380"
  alt="The target of an indirect call, jump or return is looked up in the deny list. If its bit is not set, the transfer proceeds. If it is set, CFR asks whether it is a legal target for this kind of transfer: if so the transfer proceeds, and if not the program traps with int3."
  caption="The check. A return is legal if it matches the front of the return address queue, a call if it goes to a function entry, and a jump if it goes to one of the sites allowed for it."
%}

For the call through a pointer in `main`, which legitimately goes to `vuln`, the check runs like this:

```text
0x1242: callq *%rax -> 0x11cf
1) 0x11cf < 0x12dd                  within the range of the deny list
2) 0x11cf -> 4559
3) 4559 / 8 -> idx: 569
4) readBitArr(byte_arr[569], bit)   flagged
5) ICT_type is "call" and 0x11cf is the entry of vuln: cleared, the call proceeds
```

## How it is applied

CFR takes an ELF binary as input. It finds the gadgets with Ropper, collects the metadata with Binary Ninja, and rewrites the binary with e9patch, which redirects each indirect transfer to a trampoline without changing the other instructions.

## What changes in the binary

Nothing is recompiled. Each indirect transfer is replaced by a jump to the CFR instrumentation, which runs the check and then performs the original transfer:

```text
before                           after
0x1196 <win>                     0x1196 <win>
  0x11ce: retq                     0x11xx: jmpq *CFR_Inst
0x11cf <vuln>                    0x11cf <vuln>
  0x120a: retq                     0x12xx: jmpq *CFR_Inst
0x120b <main>                    0x120b <main>
  0x1242: call *%rax               0x12xx: jmpq *CFR_Inst
```

The instrumentation sits in separate memory pages appended to the binary, so an attempt to reach it illegally ends in a segmentation fault.

## What it showed

CFR was applied to commercial off-the-shelf applications such as xterm, gimp, and git, and it was tested against the eight ROP Emporium challenges: it defended seven of them as rewritten, and the eighth after a manual patch. On the off-the-shelf applications the average overhead is 5.5% to 14.3%, compared with 61.5% for BinCFI; on the SPEC benchmarks it is higher.

The formal definitions, the evaluation and the limitations are in Chapters 7–8 of my dissertation: [Control-flow Restriction (CFR)](https://vtechworks.lib.vt.edu/server/api/core/bitstreams/de177382-d986-4482-afd6-7721056d048e/content#page=69).
