---
layout: page
title: Shroud
description: Automatic tagged memory compartmentalization on ARM MTE, with encrypted tagged pointers.
importance: 1
category: research
---

{% include research-notice.liquid %}

Shroud leverages ARM's Memory Tagging Extension (MTE) to compartmentalize sensitive data. It automatically identifies unsafe stack data, relocates it to separately tagged memory, and encrypts the tagged pointers so that a tag cannot be sniffed or guessed. It is the third contribution of my dissertation at Virginia Tech.

<p class="research-facts" markdown="1">
**Target:** C programs on ARMv8.5-A · **Built on:** LLVM 13, SVF, libdft
</p>

<p class="research-facts" markdown="1">
[The problem](#the-problem) · [The idea](#the-idea) · [How it is applied](#how-it-is-applied) · [What changes in the program](#what-changes-in-the-program) · [What it showed](#what-it-showed)
</p>

## The problem

Non-control-data attacks such as Heartbleed and Data-Oriented Programming (DOP) never hijack control flow. They read or overwrite data that the program already holds, so defenses against control-flow hijacking do not see them.

MTE assigns a tag to a memory region and to the pointers that reference it, and faults when the two do not match. It is promising for finding memory bugs, but on its own it falls short as a safeguard:

- Tag allocation on stack data is predictable.
- The tag is stored in plain text in the pointer, where it can be sniffed.
- A buffer keeps one tag for its whole length, however little of it holds input.

The running example is a minimal Heartbleed. A message from the user and a secret key share one stack buffer:

```c
#define BUFFERSIZE 500

char buffer[BUFFERSIZE] = {0};            // on the stack
strcpy(&buffer[50], "Secret key");        // the secret lives in the same buffer

scanf("%s %d", buffer, &payloadSize);     // the user sends a message and a length
for (...) { /* send payloadSize bytes of buffer back */ }   // no bounds check
```

The attacker sends a 22-byte message and asks for 400 bytes back. Even with MTE stack tagging enabled the read goes through, because the whole buffer carries one tag:

```text
heartbeat malicious_read_to_leak 400
6d 61 6c 69 63 69 6f 75 73 5f   m a l i c i o u s _
72 65 61 64 5f 74 6f 5f 6c 65   r e a d _ t o _ l e
61 6b 0  0  0  0  0  0  0  0    a k . . . . . . . .
...
53 65 63 72 65 74 20 4b 65 79   S e c r e t   K e y
```

## The idea

Shroud does three things, with no annotations from the developer:

1. **Identify.** Taint analysis narrows the unsafe stack data down to the objects that untrusted data can reach.
2. **Relocate and tag.** That data moves off the stack into separately tagged memory with a random tag. Whenever a string function changes its contents, Shroud retags it to the size of the data now in it.
3. **Encrypt.** The tagged pointer is encrypted with a one-time-pad key, and decrypted only to dereference.

For the buffer above, relocating and retagging changes what the same 400-byte read gets back:

{% include diagram.liquid
  path="shroud/memory"
  alt="Two tables comparing a 400-byte read of a buffer that holds a 22-byte message and a secret key. Without Shroud the read returns the key. With Shroud only the two granules holding the message match the pointer's tag, and the read faults at the key."
  caption="The same over-read, without and with Shroud. MTE tags memory in 16-byte granules, so a 22-byte message keeps two of them."
%}

Encryption closes the remaining gap. Even if an adversary can read the pointer, both the tag and the address are hidden, and each relocated address has its own key. In libShroud it is two short functions, lightly trimmed here:

```c
// A fresh key from the hardware random number generator.
uint64_t gen_rand_key() {
    uint64_t result;
    asm("mrs x6, rndr\n\t" "mov %0, x6\n" : "=r"(result) : : "x6");
    return result;
}

// XOR: the same call encrypts and decrypts.
uint64_t enc_dec_ptr(uint64_t ptr, uint64_t key) {
    uint64_t result;
    asm("eor %0, %1, %2\n" : "=r"(result) : "r"(ptr), "r"(key) : "x6");
    return result;
}
```

{% include diagram.liquid
  path="shroud/pointer"
  alt="A tagged pointer, with the MTE tag in bits 59 to 56, is XORed with a one-time-pad key from the ARM true random number generator. The program keeps only the encrypted pointer."
  caption="The key comes from ARM's TRNG, through the rndr instruction."
%}

## How it is applied

Shroud works on LLVM bitcode. A static taint analysis, built on LLVM's StackSafetyAnalysis and the SVF framework, finds the unsafe stack data. If a binary is available, a dynamic taint analysis based on libdft adds the runtime hot spots. The compartmentalization analysis then relocates the data and instruments calls into libShroud, a small runtime library that wraps MTE and the encryption.

{% include diagram.liquid
  path="shroud/pipeline"
  width="440"
  alt="Source code is compiled to bitcode and passes through static taint analysis and compartmentalization analysis to produce the Shroud binary, which calls libShroud at run time for MTE tagging and pointer encryption. An optional dynamic taint analysis of the original binary feeds the static analysis."
  caption="Blue marks Shroud's own stages and runtime. Grey marks the program's files. The dashed path is optional."
%}

Applying it to a program takes three steps: extract the bitcode, run the pass, and build the result for ARMv8.5 with libShroud.

```sh
extract-bc server                        # whole-program bitcode, from a wllvm build
opt -load-pass-plugin libshroud.so -passes=shroud -S server.bc -o server_shroud.ll
clang -target aarch64-linux-gnu -march=armv8.5-a+memtag+rng -fsanitize=memtag \
      server_shroud.ll shroud.o -o server_shroud
```

## What changes in the program

The developer writes nothing extra. This is what the buffer from the example becomes, simplified from the dissertation's listing and shown as C. Every string function is wrapped the same way.

```c
char *buffer = malloc(BUFFERSIZE);           // relocated off the stack
buffer = shroud_init(buffer, BUFFERSIZE);    // tagged; buffer now holds the encrypted pointer

char *plain = untag_granule(buffer, BUFFERSIZE);   // decrypt and untag for string functions
strcpy(&plain[50], "Secret key");
scanf("%s %d", plain, &payloadSize);         // the 22-byte message arrives
buffer = retag_granule(plain);               // tag the 2 granules it fills, encrypt again

for (...) { /* send payloadSize bytes back */ }    // each read decrypts buffer; MTE faults at byte 33
```

## What it showed

Shroud was evaluated on minimal versions of Heartbleed and Data-Oriented Programming, where both attacks no longer succeed, and on lighttpd, UnixBench, and NPB, where the average overhead stays between 2% and 4.2%.

The evaluation, the threat model, and the limitations are in Chapters 9–11 of my dissertation: [Shroud: Automatic Tagged Memory Compartmentalization](https://vtechworks.lib.vt.edu/server/api/core/bitstreams/de177382-d986-4482-afd6-7721056d048e/content#page=90).
