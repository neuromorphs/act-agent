# Optimizing ACT — Eliminating Unnecessary Sequential Dependencies

> A companion to [`ACT_GUIDE.md`](./ACT_GUIDE.md). Where the guide tells you how
> to *write* ACT, this tells you how to write **faster** ACT by removing `;`s
> that cost real silicon for no semantic benefit.
>
> **Read after ACT_GUIDE.md §9 (CHP) and §20 (gotchas).** Everything here
> assumes you know that inside a CHP/HSE body `;` *separates* (never terminates)
> and `,` binds tighter than `;`.

---

## Table of contents
1. [The one-sentence idea](#1-the-one-sentence-idea)
2. [Why a `;` is expensive](#2-why-a--is-expensive)
3. [When a `;` is *necessary*](#3-when-a--is-necessary)
4. [When a `;` is *spurious*](#4-when-a--is-spurious)
5. [The decision procedure (a 4-question checklist)](#5-the-decision-procedure-a-4-question-checklist)
6. [Patterns: from `;` to `,`](#6-patterns-from---to-)
7. [Anti-patterns that *look* parallelizable but aren't](#7-anti-patterns-that-look-parallelizable-but-arent)
8. [Channels: the hidden sequentializer](#8-channels-the-hidden-sequentializer)
9. [Selections and loops: sequentializing inside control flow](#9-selections-and-loops-sequentializing-inside-control-flow)
10. [Working with the tool: `act_seq_dag.py`](#10-working-with-the-tool-act_seq_dagpy)
11. [A worked example, end-to-end](#11-a-worked-example-end-to-end)
12. [Checklist before you commit](#12-checklist-before-you-commit)

---

## 1. The one-sentence idea

> **In ACT's CHP sublanguage, `,` means "run in parallel" and `;` means "run one
> after the other." The ACT compiler has **no optimizer that turns a `;` into a
> `,`** — so **every `;` you write becomes one extra layer of async
> control-flow handshake at the gate level, whether or not the two sides
> actually depend on each other.** Most `;`s in real designs are spurious: the
> two statements touch disjoint state and could legally be a `,`. Finding and
> killing them is the single highest-leverage, zero-semantics-change
> optimization available to an ACT author.

This is the framing the [Asynchronous Circuit Toolkit](https://avlsi.csl.yale.edu/act/)
is built around. From the CHP wiki page itself:

> Since circuit instances implicitly run in parallel, there's no actual
> requirement for an explicit parallel composition operator at the level of
> circuit modules. Internal parallelism where the two statements do not write a
> variable that is read by the other can use the `,` separator.

The compiler checks this *invariant* (`act/act/lang_chp.cc::_check_concurrent_conflicts`:
two `,` branches may not have one writing what the other reads/writes) but it
will **never** rewrite your `;` into a `,` for you. That rewrite is the author's
job. This guide is the playbook.

---

## 2. Why a `;` is expensive

A `;` is a **join** — a synchronization point. `S1 ; S2` means *"S1 fully
completes, *then* S2 starts."* At the production-rule / gate level this is
realized as a control sequence:

```
S1 ──done──▶ [join] ──go──▶ S2
```

That join is a C-element (or equivalent completion tree) plus the routing to feed
it. A `,` has none of that:

```
S1 ─┐
     ├──▶ (both done) ──▶ next
S2 ─┘
```

Wait — both diagrams have a join? Yes, but the **difference is the dependency
length**, i.e. the *depth* of the handshaking chain. In a sequence

```
A ; B ; C ; D ; E
```

the enable of `E` is gated by the completion of `D`, which is gated by `C`,
which is gated by `B`, which is gated by `A` — a **5-deep** chain of
acknowledge→enable handshakes. If `A…E` are independent (disjoint writes,
disjoint reads, no shared channel), they could all be a single `,`:

```
A, B, C, D, E
```

— a **1-deep** join. The latency drops from 5 handshake round-trips to 1, the
area for the join tree drops, and the cycle time of any enclosing loop drops
proportionally.

**Each unnecessary `;` is one more layer of async control flow. There is no
"simple `;`" — the compiler does not special-case `x := 1 ; y := 2` into
`x, y`. One semicolon = one layer, always.** This is the asymmetry the title of
this guide refers to, and it is why eliminating spurious `;`s is worth doing
even when the bodies look trivial.

---

## 3. When a `;` is *necessary*

A `;` between `S1` and `S2` is **necessary** (genuinely sequential, cannot
become `,`) iff `S1` and `S2` have a data or synchronization hazard. Concretely,
iff **any** of:

| Hazard | Meaning | Example |
|---|---|---|
| **RAW** (read-after-write) | `S2` reads something `S1` wrote | `imm := instr{31..20}; x := imm + 1` |
| **WAR** (write-after-read) | `S2` writes something `S1` read | `a := b; b := 1` |
| **WAW** (write-after-write) | `S2` writes something `S1` wrote | `x := f(); x := x + 1` |
| **CHANNEL** | `S1` and `S2` both use the **same channel** | `mmu.req!pkt; mmu.resp?r` — the send and recv are a CSP pair |

These are the *only* things that force sequencing. If none hold, the `;` is
spurious.

> **Why CHANNEL forces sequencing.** ACT's conflict checker forbids two
> parallel (`,`) branches from both touching the same channel — a channel is a
> zero-slack rendezvous, and you cannot have two rendezvous on one wire
> concurrently. So `X!e ; Y?v` on the *same* `X` is necessarily `;`; on
> *different* channels it's a candidate for `,`. Note `mmu.req!pkt;
> mmu.resp?r` is necessary **not** because of a shared name but because both
> ends are on the *same* channel `mmu` (the send and its matching recv are one
> handshake). See §8.

> **Note on over-conservatism with structs.** A surface parser can't resolve a
> struct field like `pkt.rs1_addr` to a specific electrical node the way the
> ACT compiler's `act_connection` does. The DAG tool therefore matches on the
> **root** identifier (`pkt`), which is the safe over-approximation: writing
> `pkt` then reading `pkt.anything` is always a real RAW. The cost is that two
> *disjoint* fields of the same struct (`pkt.a := 1 ; pkt.b := 2`) get flagged
> as a (spurious-but-marked-necessary) WAW. The tool's tooltip shows the full
> field names so you can tell these apart by eye.

---

## 4. When a `;` is *spurious*

A `;` is **spurious** — a free optimization opportunity, safe to rewrite to `,` —
iff `S1` and `S2` have **no** RAW, WAR, WAW, or shared-channel hazard. The
common shapes:

- **Disjoint writes, no reads crossing.** `neg5 := -(int(5,32)); neg10 := -(int(10,32));` —
  each writes a distinct variable and reads only constants. All three `;`s here
  are spurious; the whole chain can be one `neg5, neg10, neg3, neg16, neg1`.
- **Independent channel receives.** `addr_core?addr; mode_core?mode;` — two
  different channels, two different target variables. Spurious →
  `addr_core?addr, mode_core?mode;`.
- **Independent computes into different vars.** `op := mode.op; size := mode.size;`
  — reads disjoint fields, writes disjoint vars. Spurious → `op := mode.op, size := mode.size;`.
- **A `log()`/`assert()` that only reads already-stable state, followed by
  something that doesn't touch what it read.** `assert(r = 8, ...); log("done")` —
  the log reads nothing → spurious.

> **The defining test** (which is exactly the test the ACT compiler applies to
> *already*-parallel `,` branches, in `_check_concurrent_conflicts`): *could
> these two statements legally be `s1, s2` instead of `s1 ; s2`?* If yes, the
> `;` is spurious. The compiler would *accept* `s1, s2`; it just won't *suggest*
> it to you.

---

## 5. The decision procedure (a 4-question checklist)

For each `;` you wrote (or that the DAG tool flags orange/SPURIOUS), ask, in
order:

1. **Does the right side *read* anything the left side *wrote*?** → RAW → keep `;`.
2. **Does the right side *write* anything the left side *read*?** → WAR → keep `;`.
3. **Does the right side *write* anything the left side *also wrote*?** → WAW → keep `;`.
   *(Caveat: if both are disjoint fields of the same struct and you're sure the
   fields never alias, this is a false alarm — see the struct note in §3.)*
4. **Do both sides use the *same* channel?** (send and/or recv on one named
   channel) → CHANNEL → keep `;`.

If all four are "no", **rewrite the `;` to a `,`** (grouping with parens if
needed for precedence, since `,` binds tighter than `;`).

> **Precedence gotcha when converting.** `,` binds *tighter* than `;`. So
> `a; b, c; d` means `a ; (b, c) ; d` — `b` and `c` are parallel, sequenced
> between `a` and `d`. If you convert *all* of them to parallel you must write
> the grouping explicitly: `a, b, c, d` (no `;`), or if only part:
> `(a, b), (c, d)` etc. When in doubt, parenthesize: `(a, b, c)` is unambiguous.

---

## 6. Patterns: from `;` to `,`

Each pattern shows the *before* (spurious `;`s) and the *after* (parallel `,`),
with the hazard test satisfied.

### 6.1 Independent variable initializations
```act
// before — 4 sequential layers
neg5  := -(int(5,32));
neg10 := -(int(10,32));
neg3  := -(int(3,32));
neg1  := -(int(1,32));

// after — 1 layer (all disjoint writes, constant-only reads)
neg5  := -(int(5,32)), neg10 := -(int(10,32)),
neg3  := -(int(3,32)),  neg1  := -(int(1,32));
```

### 6.2 Independent channel receives (different channels)
```act
// before — two sequential rendezvous on two different channels
addr_core?addr; mode_core?mode;

// after — both receive in parallel; addr and mode are disjoint targets
addr_core?addr, mode_core?mode;
```

### 6.3 Independent field extractions from the *same already-resolved* word
```act
// before — six sequential slice assignments of the same instr
opcode := instr{6..0};
rd     := instr{11..7};
funct3 := instr{14..12};
rs1    := instr{19..15};
rs2    := instr{24..20};
funct7 := instr{31..25};

// after — all six read disjoint bits of the (stable) instr, write disjoint vars
opcode := instr{6..0}, rd := instr{11..7}, funct3 := instr{14..12},
rs1    := instr{19..15}, rs2 := instr{24..20}, funct7 := instr{31..25};
```

### 6.4 Independent compute + independent setup, only joined later
```act
// before — imm reconstruction, regfile read, and size selection done in series
imm := (instr{31..25} << 5) | instr{11..7};
[ instr{31} = 1 -> imm := imm | ((-(int(1,32))) << 12) [] else -> skip ];
req_pkt.rs1_addr := rs1; req_pkt.rs1_valid := true;
req_pkt.rs2_addr := rs2; req_pkt.rs2_valid := true; req_pkt.rd_valid := false;
rf.req!req_pkt; rf.resp?resp_pkt;
[ funct3 = 0b000 -> mode_core.size := size_mem_t.BYTE [] ... ];
mode_core.op := op_mem_t.W;

// after — the four independent groups run concurrently; only the final
// addr_core (which needs imm AND resp_pkt.rs1_data) is sequenced after.
(
  imm := (instr{31..25} << 5) | instr{11..7};
  [ instr{31} = 1 -> imm := imm | ((-(int(1,32))) << 12) [] else -> skip ]
),
(
  req_pkt.rs1_addr := rs1, req_pkt.rs1_valid := true,
  req_pkt.rs2_addr := rs2, req_pkt.rs2_valid := true, req_pkt.rd_valid := false;
  rf.req!req_pkt; rf.resp?resp_pkt
),
(
  [ funct3 = 0b000 -> mode_core.size := size_mem_t.BYTE [] ... ],
  mode_core.op := op_mem_t.W
);
addr_core := compute_addr(resp_pkt.rs1_data, imm);   // <-- the only necessary ;
```

### 6.5 A `log`/`assert` that reads nothing new, after the work is done
```act
// before
r := alu(int(16,32), int(2,32), 0b101, 0b0000000);
assert(r = 4, "SRLI 16>>2: want 4, got ", r);
log("alu_test: all assertions passed")

// after — the log reads no variables; it can run concurrently with the assert
r := alu(int(16,32), int(2,32), 0b101, 0b0000000);
assert(r = 4, "SRLI 16>>2: want 4, got ", r), log("alu_test: all assertions passed");
```
*(The assert→log `;` is genuinely spurious: assert reads `r`, log reads
nothing, nothing after writes `r`.)*

---

## 7. Anti-patterns that *look* parallelizable but aren't

### 7.1 Same channel, both ends — even with different variables
```act
mmu.addr_core!addr; mmu.mode_core!mode;   // ✗ if addr_core and mode_core are the SAME channel
mmu.req!pkt; mmu.resp?r;                   // ✓ necessary: send then recv on ONE channel (a CSP pair)
```
Two sends on the **same** channel must be sequential (a channel is one
rendezvous point). Two sends on **different** channels can be `,`. The DAG
tool's `CHANNEL` edge label tells you which.

### 7.2 Reading a field of a struct that was just written whole
```act
pkt := req_recv;            // writes the whole struct
x := pkt.rs1_data;          // reads a field → RAW on root `pkt`  → NECESSARY
```
The tool matches on the root `pkt`, so this is correctly flagged RAW. Do **not**
parallelize.

### 7.3 A genuine dependency chain masquerading as "two computes"
```act
// JALR: target = (rs1 + imm) & ~1 — a real two-step dependency
next_pc := alu(resp_pkt.rs1_data, imm, 0b000, 0b0000000);   // sum
next_pc := alu(next_pc, ~(int(1,32)), 0b111, 0b0000000);    // mask the sum
```
The second `alu` reads `next_pc` that the first wrote → **WAW+RAW, necessary**.

### 7.4 Selections that *read* what an earlier selection *wrote*
```act
[ ... -> is_write := true [] else -> is_write := false ];
[ ... -> is_read  := true [] else -> is_read  := false ];
[ is_write -> wdata_core?wdata ... ];      // reads is_write → must follow the first select
```
The first→third `;` is necessary (RAW on `is_write`). The second→third `;`
reads `is_read` only if the third's guard used it — read the guards carefully.

### 7.5 Loop-carried state
Inside `*[ ... ]`, a variable assigned in one iteration and read in the next
iteration's guard is a loop-carried dependency. The `;`s that establish that
state before the loop body's guard are necessary. Don't strip `;`s that feed a
loop guard.

---

## 8. Channels: the hidden sequentializer

A channel action (`X!e`, `X?v`, `X!`, `X?`, exchange `X!e?v`) is a **blocking
rendezvous**. The single most important rule for channel `;`s:

> **Two actions on the *same* channel are necessarily sequential** (a channel
> is one synchronization point; you can't have two concurrent rendezvous on it).
> Two actions on *different* channels are independent and can be `,`.

So:

```act
// NECESSARY (same channel `rf.req`/`rf.resp` is one handshake pair)
rf.req!req_pkt; rf.resp?resp_pkt;

// SPURIOUS (different channels, disjoint vars) → can be ,
addr_core?addr, mode_core?mode;
```

**Exchange channels** (`X!e?v` / `X?v!e`) count as *one* action on `X` (both
halves are one rendezvous) — they don't self-sequence, but two exchanges on the
same `X` still do.

**Split-phase / two-phase** (`X!+`, `X?-`, etc.) — these are the *halves* of
one handshake. `X!+ ; X!-` is a forced sequence by construction (the down-phase
must follow the up-phase on the same channel). Don't try to parallelize the two
halves of one handshake — the DAG tool flags them `CHANNEL`.

---

## 9. Selections and loops: sequentializing inside control flow

`;`s **inside** a selection branch or loop body are still `;`s — they cost the
same handshake layer. The flatten-into-the-iteration is what the DAG tool shows
(see §10). Two specific cases:

### 9.1 Sequential within one guarded branch
```act
[ g ->
    a := 1;    // <-- this ; is inside the branch
    b := 2     // a and b disjoint → SPURIOUS → a := 1, b := 2
]
```
If `a` and `b` are disjoint, the `;` inside the branch is spurious just like a
top-level one. The tool inlines the branch and flags it.

### 9.2 Two selections back-to-back
```act
[ g1 -> ... ];   // select 1
[ g2 -> ... ];   // select 2 — the ; between them
```
The `;` between two selections is necessary iff select-1 *writes* something
select-2 *reads* (or vice versa). If both only read inputs and write disjoint
outputs, the `;` is spurious — but **be careful**: converting two blocking
selections to parallel may change liveness if either waits on state the other
mutates. Only parallelize selections whose guards don't depend on each other's
side effects. When in doubt, keep the `;`.

### 9.3 Loops: don't break the iteration
Inside `*[ body ]`, the `;`s in `body` define the *iteration*. Reordering or
parallelizing across the loop boundary (the implicit back-edge) is not something
this guide or the DAG tool recommends — the tool draws the loop as one node and
inlines one iteration's `;`s, which is what you should reason about.

## 10. `act_seq_dag.py`: automatic checking tool

See `act2dag/README.md`.