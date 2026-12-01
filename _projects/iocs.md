---
layout: page
title: IOCS
description: Input-oriented object compartmentalization, driven by the input a program actually receives.
importance: 2
category: research
---

{% include research-notice.liquid %}

IOCS places the program objects that untrusted input reaches into separate compartments. It identifies those objects from the input itself, using hybrid taint analysis, and rewrites the assembly so that accesses to them go through a compartment table. It appears as IBCS, the Input-Based Compartmentalization System, in my dissertation at Virginia Tech.

<p class="research-facts" markdown="1">
**Target:** C programs on x86-64 Linux · **Built on:** Intel PIN with libdft64, SUTURE, Binary Ninja
</p>

<p class="research-facts" markdown="1">
[The problem](#the-problem) · [The idea](#the-idea) · [How it is applied](#how-it-is-applied) · [What changes in the program](#what-changes-in-the-program) · [What it showed](#what-it-showed)
</p>

## The problem

Most external exploits rely on a server application's external inputs. Compartmentalization confines the damage they can do, but someone has to decide which data to protect. Many techniques rely on developer annotations for that, which increases the Trusted Computing Base and puts pressure on developers to balance security against performance. Static analysis alone tends to overapproximate.

The running example is a tiny web server. Here is the part of it that matters:

```c
typedef struct {
    char filename[512];
    off_t offset;
    size_t end;
} http_request;

void parse_request(int fd, http_request *req) {
    ...
    url_decode(filename, req->filename, MAXLINE);   // MAXLINE is 1024; filename holds 512
}

void process(int fd, struct sockaddr_in *clientaddr) {
    http_request req;                               // a local, on the stack of process
    parse_request(fd, &req);
    ...
}
```

`url_decode` writes up to 1024 bytes into a 512-byte buffer. A longer URL overflows `req` and can overwrite the return address of `process`.

## The idea

IOCS lets the input decide what to protect, with no annotations from the developer:

1. **Identify.** Dynamic taint analysis records the functions that a real input reaches, and static taint analysis adds what a single run can miss. Pointer offset trees then lift a tainted pointer parameter to the caller's object that it points to.
2. **Compartmentalize.** Each identified object moves to its own memory page.
3. **Rewrite.** IOCS rewrites the assembly so that accesses to the object go to its page, without modifying the compiler.

For the code above, the overflow is in `url_decode`, but the buffer belongs to `process`. This is the pointer offset tree IOCS builds for it:

```text
Root Function: process, Register Offset: -544 (req)
  └─ Function: parse_request, Register Offset: -4160 (arg 1, req)
     └─ Function: url_decode, Register Offset: -48 (arg 1, dest)
```

So the object to protect is `req`, at `-544(%rbp)` in `process`. Once it moves to its own page, the same overflow has nowhere to go:

{% include diagram.liquid
  path="iocs/memory"
  alt="Two tables comparing what a 1024-byte URL does to a 512-byte filename buffer. Without IOCS the buffer is on the stack, and the URL overwrites the rest of the frame and the return address. With IOCS the buffer is in its own page, the overflow stays in that page, and the return address is untouched."
  caption="The same 1024-byte URL, without and with IOCS."
%}

The pages are reached through a compartment table. A small library that IOCS generates for the program sets it up before `main` runs. In outline:

```c
void *table[4];                          // one slot for each protected object
for (int i = 0; i < 4; i++)
    table[i] = mmap(...);                // each object gets its own page
_writegsbase_u64((uint64_t)table);       // %gs now holds the table's address
```

IOCS found four objects to protect in this server, and `req` is one of them. Each one keeps its place in the source, but its storage moves:

{% include diagram.liquid
  path="iocs/table"
  width="700"
  alt="Three columns. On the left, four objects where the compiler put them on the stack: clientaddr in main, rio in parse_request, req in process, and n in writen. In the middle, the compartment table with one slot for each. On the right, the page each object moves to. The row for req is highlighted: it goes from -544 off the frame pointer in process, through slot 16, to its own page."
  caption="From the source to the table. Slots are 8 bytes apart, so req, the third object, is slot 16."
%}

## How it is applied

IOCS works in two phases. Identification runs the program on real input under Intel PIN and libdft64, runs SUTURE on its bitcode, and builds the pointer offset trees. Enforcement creates the compartment table and rewrites the assembly that the compiler emitted. At run time, a small library maps the pages and loads the table's address into `%gs`.

{% include diagram.liquid
  path="iocs/pipeline"
  width="500"
  alt="Untrusted input drives a dynamic taint analysis, and the source code feeds a static taint analysis. Both feed pointer offset trees, which give the objects to protect. Compartment creation then produces the compartment table library, and assembly rewriting produces the rewritten binary."
  caption="Blue marks IOCS's own stages and runtime. Grey marks the program's files. Red marks the untrusted input."
%}

After a one-time setup, applying it to a program is one command, and the result runs with its table preloaded.

```sh
scripts/iocs setup                                 # submodules, images, smoke tests
IOCS_REWRITE_MODE=tree scripts/iocs run tiny       # taint analyses, rewrite, link, test
LD_PRELOAD=./lib/table.so ./tiny.new 9999          # the rewritten server and its table
```

## What changes in the program

The developer writes nothing extra. These three lines of `process` touch `req` in three different ways:

```c
parse_request(fd, &req);        // takes the address of req
if (req.end == 0) {             // loads a member of req
    req.end = sbuf.st_size;     // stores to a member of req
}
```

<!-- Rouge has no AT&T assembly lexer. The assembly blocks use "sh" so that the # comments are dimmed. -->

The compiler emitted them as offsets from the frame pointer:

```sh
leaq    -544(%rbp), %rdx            # &req
movq    -24(%rbp), %rax             # load req.end
movq    %rax, -24(%rbp)             # store req.end
```

IOCS replaces each instruction with a macro that goes through the table. The numbers are the slot, the offset of the member inside the object, and the width in bits:

```sh
lea_gs            %rdx, 16              # &req: slot 16
mov_mem_load_gs   %rax, 16, 520, 64     # load req.end: slot 16, byte 520
mov_mem_store_gs  %rax, 16, 520, 64     # store req.end
```

A macro is a few instructions. This is the load, shown for the 64-bit case:

```sh
.macro mov_mem_load_gs dest, offset, disp, value
    rdgsbase %r11                   # base of the compartment table
    mov   \offset(%r11), %r11       # the page that holds the object
    lea   \disp(%r11), %r11         # the member inside it
    movq  (%r11), \dest             # the load itself
    movq  $0, %r11
.endm
```

## What it showed

IOCS was applied to the tiny web server, to all 105 programs of GNU Coreutils 8.31, and to Nginx 1.3.9. The rewritten programs run like the originals, and on Nginx the average overhead is 3%.

The evaluation and the limitations are in Chapters 12–14 of my dissertation, under the system's earlier name: [IBCS: Input-Based Compartmentalization System](https://vtechworks.lib.vt.edu/server/api/core/bitstreams/de177382-d986-4482-afd6-7721056d048e/content#page=111).
