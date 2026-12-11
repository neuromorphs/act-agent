# Writing ACT — Agent Reference Guide

> A practical, self-contained reference for writing **ACT** (the Asynchronous Circuit
> Toolkit language) and using the **ACT standard library**. Written for future agent
> sessions so they can answer questions and edit `.act` code without re-reading the
> upstream docs from scratch.
>
> **Primary sources** (read + distilled on 2026-07-06; wiki and stdlib re-checked on
> 2026-12-11 against the installed toolchain):
> - ACT language docs: https://avlsi.csl.yale.edu/act/doku.php?id=language:start
> - Standard library: https://github.com/asyncvlsi/stdlib
> - Stdlib docs index: https://avlsi.csl.yale.edu/act/doku.php?id=stdlib:start
>
> **Offline copies live in this repo:**
> - `act-reference/wiki/` — raw wiki markup for every language page (`language__*.txt`),
>   plus the tool/config pages this guide relies on (`tools__*.txt`, `stdoptions__*.txt`,
>   `config__*.txt`)
> - `act-reference/stdlib/` — clone of `asyncvlsi/stdlib` at commit `b35bc2e`
>   (2026-11-26), without `.git`
>
> To refresh the wiki copies, any DokuWiki page can be fetched raw via
> `...doku.php?do=export_raw&id=<namespace:page>` (e.g. `language:langs:chp`). A Node
> script pattern is in the "Re-fetching docs" appendix.
>
> **The ACT toolchain** is expected on `$PATH`, with `$ACT_HOME` pointing at the install
> root. Binaries normally live in `$ACT_HOME/bin` (`actsim`, `prsim`, `prs2net`,
> `prs2sim`, `chp2prs`, `synth2`, `interact`, `aflat`, `actflat`, `v2act`/`sv2act`,
> `prs2cells`, `dflowmap`, ...), the standard library in `$ACT_HOME/act` (so
> `import std::channel; open std::channel;` resolves `e1of2` out of the box), and
> technology configs in `$ACT_HOME/conf/<tech>`. Netlist tools default to the `generic`
> technology; select another with an **attached** `-T<tech>` flag (e.g. `-Tsky130`) or
> by exporting `ACT_TECH=sky130` *before* running.
> **Caveat:** the tools are under active development, so some *correct* usages still
> crash them. Claims marked "verified" below were re-run against the toolchain used for
> this revision (2026-12-11); versions differ between installs. Upstream parser tests
> live in the ACT/actflow source tree under `act/act/test`; this repo does not ship a
> separate `testcases/` directory.

---

## Table of contents
1. [Mental model & toolflow](#1-mental-model--toolflow)
2. [File anatomy, imports, namespaces](#2-file-anatomy-imports-namespaces)
3. [Types: parameters vs circuit elements](#3-types-parameters-vs-circuit-elements)
4. [User-defined types](#4-user-defined-types-defproc-defcell-deftype-defchan-defenum-defptype)
5. [Templates & parameters](#5-templates--parameters)
6. [Connections, arrays, ports](#6-connections-arrays-ports)
7. [Control flow & syntactic replication](#7-control-flow--syntactic-replication)
8. [Expressions & bit-widths](#8-expressions--bit-widths)
9. [Sublanguage: CHP (and chp-txt)](#9-sublanguage-chp-and-chp-txt)
10. [Sublanguage: HSE](#10-sublanguage-hse)
11. [Sublanguage: PRS](#11-sublanguage-prs-production-rules)
12. [Sublanguage: dataflow](#12-sublanguage-dataflow)
13. [Auxiliary: spec, sizing, refine](#13-auxiliary-bodies-spec-sizing-refine)
14. [Implementation relation & overrides](#14-implementation-relation--overrides)
15. [Interfaces & ptype](#15-interfaces--ptype)
16. [Functions (internal & external)](#16-functions-internal--external)
17. [Debugging & logging](#17-debugging--logging)
18. [Standard library tour](#18-standard-library-tour)
19. [Idioms cookbook](#19-idioms-cookbook)
20. [Gotchas & footguns](#20-gotchas--footguns)
21. [Cheat-sheet](#21-cheat-sheet)
22. [Appendix: re-fetching docs](#22-appendix-re-fetching-docs)

---

## 1. Mental model & toolflow

ACT is a **hierarchical, lexically-scoped circuit description language** for asynchronous
(clockless) VLSI. One `.act` file can describe the *same* circuit at multiple levels of
abstraction, from a high-level program down to individual transistors.

**Three processing phases** (errors are reported as soon as detectable):
1. **Parse** → internal data structures.
2. **Expand / elaborate** → substitute parameters, producing a concrete hierarchical netlist.
3. **Instantiate** → create data structures for every circuit element.

**Levels of abstraction** for a process, from most abstract to most concrete:
- **CHP** — communicating processes; channels + full expression syntax.
- **dataflow** — static dataflow graph (treated as fine-grained parallel CHP).
- **HSE** — handshaking expansions; sequencing but all variables are Boolean.
- **PRS** — production rules = pull-up/pull-down networks (gates).
- **device** — transistors (no separate syntax; PRS already captures this).

A process may contain several of these bodies simultaneously. When a tool needs *one*,
the **default selection order is PRS → HSE → CHP** (first one present wins). The
selection can be overridden per-process-type via a `-cnf=file.conf` config file, and the
`refine { }` body can be selected with `-ref=N`.

**File extensions:** `.act` normally. Use `.actx` if the file relies on the C preprocessor
(`#line` directives, `#define` macros); ACT understands `#line`.

**Tools** (normally installed under `$ACT_HOME/bin`):
- `actsim` — high-level (CHP/dataflow) + mixed simulator; consumes `log()`/`assert()`.
  Note: a top-level process with *no* CHP/dataflow body produces no simulation output
  and exits cleanly (it has nothing to step). Feed it commands on stdin, e.g.
  `printf 'step 100\nquit\n' | actsim -t 1ns file.act top`. The expected
  `WARNING: ... substituting chp model (requested prs, not found)` lines are normal;
  silence them with `-Wlang_subst:off`. `cycle` also works as a command.
- `prsim` — production-rule / gate-level simulator (**deprecated** upstream in favour of
  `actsim`). It reads a flattened PRS text file, not a `.sim` file: `aflat file.act >
  file.prs` then `prsim -r file.prs` (`-r` disables readline, useful for piped scripts).
  `aflat` only emits circuits that are instantiated at global scope, so the entry file
  needs a top-level instance (e.g. `top t;`).
- `prs2sim` — PRS → **switch-level** `.sim`/`.al` files for external simulators such as
  irsim/cosmos, **not** for `prsim`. Its second argument is the *process name*, not the
  output filename: `prs2sim file.act top` creates `top.sim` and `top.al`.
- `prs2net` — PRS → SPICE/transistor netlist. (Historically aliased `netgen`; the binary
  here is `prs2net`.) Invocation is `prs2net -p <proc> file.act`;
  `-T<tech>` chooses a configuration directory (`-Tsky130`, not `-T sky130`).
- `chp2prs`/`synth2` — CHP → circuit (uses the `refine` convention). Typical synthesis:
  `synth2 -F decomp -p proc -o mid.act in.act`, then
  `synth2 -F ring -ref=1 -C bd -p decomp_proc -o out.act mid.act`.
- `aflat` — flatten global instances to a PRS text file (good for checking parse/elab).
  `actflat -p <proc> file.act` is the hierarchical/instance dump.
- `interact` — interactive driver over an `.act` file and the main ASIC-flow tool.
- Environment: `$ACT_HOME` (install root), `$ACT_PATH` (colon-separated project search
  path), `$ACT_TECH` (technology name; the library sets it to `generic` when no `-T` is
  given, and reads it as the default if already exported), and `$ACT_STD_CMDLINE`
  (space-separated standard ACT options applied to every tool invocation). Import search
  order: current dir → `$ACT_PATH` → `$ACT_HOME/act`. The installed stdlib ships under
  `$ACT_HOME/act`, so `import std::channel;` works with no extra setup.
- Common ACT options (come before tool-specific options):
  `-T<tech>` (attached), `-Dname=value` (define a global `pint`/`pbool`),
  `-Wname:on|off` (warnings; comma-separated names accepted), `-ref=N` (refinement
  level), `-cnf=file` (extra config), `-Vconfig` (config paths), `-log=file`.

---

## 2. File anatomy, imports, namespaces

```act
import std::channel;        // namespace import → std/channel/_all_.act (then std/channel.act)
import std::data;           // namespace import → std/data/_all_.act (then std/data.act)
open std::channel;          // bring names into scope (also un-exports gating)
open std::data;             //   ...and the data types (d1of2, dualrail, ...)

// global signals (Global namespace) — declared at outermost scope
bool Reset, Reset_;

namespace mylib {
  export defproc buffer (chan?(bool) l; chan!(bool) r) { ... }
}

mylib::buffer b;            // instantiate at top level (only allowed in Global ns)
```

> **Imports + `open` in practice (verified against the installed stdlib):** to use a
> stdlib channel/data type like `e1of2` or `d1of2` *bare* (un-qualified), you must
> both **import** the namespace it lives in **and** **`open`** it — `import` alone
> only makes the namespace reachable via its fully-qualified name (`std::channel::e1of2`).
> Two equivalent idioms both work: the path-based `import "std/channel.act";` followed
> by `open std::channel;`, or the namespace form `import std::channel;` followed by
> `open std::channel;`. (`import std;` then `open std::channel; open std::data;` also
> works, pulling in the whole `std` tree.) Forgetting the `open` gives
> `Could not find specified type: e1of2`.

**Imports** must be at the very top of the file. Re-importing the same file in the same
or an outer scope is silently skipped. `import foo;` looks for `foo/_all_.act` then
`foo.act`.

**Namespaces** prevent name clashes. Key rules:
- Types are **private** to a namespace unless prefixed with `export`.
- `export` only exposes a type **one level up**. To go further, `export namespace inner { ... }`.
- A user namespace may contain type definitions + *global data/channel* instances, but
  **no global process instances** (only the `Global` namespace can instantiate circuits).
- `open ns;` adds `ns` to the type search path AND grants access to *non-exported* names
  (fails if names don't resolve uniquely).
- `open a -> b;` **renames** namespace `a` to `b` (old name gone) — used to dedupe two
  files that both define `lib`.
- `import a => b;` **moves** namespace `a` into `b` (so it becomes `b::a`).
- Fully-qualified names use `::`, e.g. `::std::channel::e1of2`.

---

## 3. Types: parameters vs circuit elements

Two fundamental categories:

**Parameter (meta) types** — evaluated at expansion time, build/parameterize the circuit.
They start with `p`. **Immutable once set** in global/template scope (can only be assigned
once); mutable inside a type body.
- `pint` (64-bit *signed* at eval time), `preal`, `pbool`, `ptype` (a type-valued param).
- Parameter structs: `defptype name (pint a,b; pbool c);`

**Circuit-element types** — physical entities.
- `bool` — one electrical node. Everything ultimately lowers to `bool`s.
- `int<W>` — W-bit **unsigned** integer (default `int` = `int<32>`).
- `enum<N>` — integer restricted to `0..N-1`; power-of-two ranges are type-equivalent to
  the matching `int` (`enum<2>` ≡ `int<1>`).
- `chan(T)` — channel carrying `T` (default `chan` = `chan(int<32>)`).
  - Exchange channel: `chan(TtoR, RtoS)` — data both directions per action.

**Declarations & initializers:**
```act
bool a, b, n1;
pint x, y, z;
pint a = 5, c = 8;      // params can have a single initializer; evaluated left-to-right
preal w = 8.9;
int<37> big;            // 37-bit int
enum<5> e;              // 0..4
```

**Arrays** (C-style, but ranges & sparse arrays supported):
```act
bool x[10];             // x[0..9]
bool w[4..7];           // explicit range
bool y[5][3];           // multi-dim
bool n[5]; bool n[10..12];  // SPARSE: extend an existing array with a disjoint range
int ar[5*3];            // range may be any pint expression
```
Overlapping ranges are an error ("each index created once"). Array port declarations in a
port list **must be dense and 0-indexed** (`d[10]`, not `d[0..9]`); ports can't become sparse.

**Directional flags** (mainly for ports; extra static checking):
```act
bool  x;   // read or written
bool! y;   // must be written, may be read   (output)
bool? z;   // must be read, cannot be written (input)

chan(int)  c;  // send or receive
chan!(int) o;  // send only
chan?(int) i;  // receive only
```
> **The `(...)` around a channel's payload type is mandatory — in the installed
> toolchain even a bare `chan`/`chan?`/`chan!` with NO payload is a parse error.**
> This holds for a bare type name and for a parameterized builtin alike:
> `chan?(op_t)`, `chan!(int<W>)`, `chan?(addr_t)`, `chan!(enum<4>)`. Writing
> `chan?op_t` or `chan!int<W>` (no parens) is a **parse error**. Unlike what the
> upstream wiki loosely suggests, the bare defaults `chan` / `chan!` / `chan?`
> (payload omitted, “defaulting to `int<32>`”) **do not parse** in the current
> parser either — you must always spell the payload, e.g. `chan(int)` /
> `chan!(int)` / `chan?(int)` (and `chan(int)` is the true default-width channel).
> If you want the implicit `int<32>` payload, write `chan(int)` explicitly. (The
> wiki's “bare `chan` defaults to `int<32>`” wording describes the *type* semantics
> of `chan` without `<...>`, not a parser feature you can rely on in source.)
For user-defined types, port *members* can carry 5 forms so `T?`/`T!` propagate correctly:
`bool d0` (none), `bool! d0`, `bool? d0`, `bool?! d0` (`?`→`?`, `!`→`!`),
`bool!? d0` (`?`→`!`, `!`→`?`). See `e1of2` in the stdlib.

Reserved names: `self`, `selfack` (used by methods/functions/exchange channels).

---

## 4. User-defined types (`defproc`, `defcell`, `deftype`, `defchan`, `defenum`, `defptype`)

All share the shape: **`<kw> Name [<: Parent] (port-list) [:> interfaces] { body }`**.
An empty body or a lone `;` is a **forward declaration** (for mutual recursion); a later
definition must match the signature exactly.

| Keyword     | Creates                | Ports may be                          | Body may contain |
|-------------|------------------------|---------------------------------------|------------------|
| `defproc`   | a process (module)     | data + channel types (no params)      | instances, connections, all sublanguages, `refine` |
| `defcell`   | a cell (like defproc)  | same                                  | same — semantically "a gate/leaf"; helps automation tools |
| `deftype`   | data type / struct     | data types only (no chan/proc)        | connections, `spec`, `methods` |
| `defchan`   | channel type           | data + channel types                  | connections, `spec`, `methods` |
| `defenum`   | enumeration            | —                                     | symbolic constant list |
| `defptype`  | parameter struct       | parameter types                       | — |

**Process / cell:**
```act
defproc test (bool n, m; bool p, q) { ... }   // ; separates groups of different types
defproc test2 (bool a,b,c, d[10]) { ... }      // arrayed port (dense, 0-indexed)
defproc tb () { ... }                          // no ports — STILL needs empty ()
```
`defcell` == `defproc` but signals "leaf/standard gate" (NAND, C-element, completion
logic). Only the port names are visible externally (via dot-notation); locals are private.

**Punctuation of the header & body** — ACT has **two different `;` regimes**; mixing them up
is the most common parse error:
- **Port list:** `;` separates groups of *different* types, `,` separates same-type names,
  and there is **no trailing separator** after the last port:
  `defproc p (bool a; int<4> b)` — *not* `... int<4> b;)`.
- **Empty port list is mandatory when there are no ports:** write `defproc tb () { ... }`
  (a testbench, typically). `defproc tb { ... }` is a **parse error**.
- **Structural body items are `;`-TERMINATED, C-style** — every instance declaration,
  connection, and local declaration ends with `;`, *including the last one*:
  ```act
  defproc tb () {
    src a; sink b;        // instance decls — each ends with ;
    a.out = b.in;         // connection   — ends with ; (yes, even the last one)
    chp { *[ a.out?x ] }  // language block — NO ; after the } (like a C function body)
  }
  ```
- A **language / construction sub-block takes no trailing `;`**: `chp {}`, `prs {}`,
  `hse {}`, `dataflow {}`, `spec {}`, `sizing {}`, `refine {}`, and construction-time
  `[ ... ]` / `*[ ... ]` / `( ... )` are each followed directly by the next item or the
  closing `}` — never `};`.
- This is the **opposite** of the rule *inside* CHP/HSE/PRS/dataflow, where `;` is a
  **separator** and the last statement has no `;` (see §9). Rule of thumb: *structural
  level → `;` terminates (like C); sequencing inside a body → `;` separates.*

**Data type** (implements a built-in, provides `set`/`get`):
```act
deftype d1of <: enum<N> (bool?! d[N]) {
  spec { exclhi(d) }
  methods {
    set { (,i:N: d[i]-); d[self]+ }        // self = the int/bool value
    get { [([]i:N: d[i] -> self:=i)] }
  }
}
```
- `self` = the built-in value the type implements.
- `get` waiting (all rails low) is an **error** for data (unlike channels, which may wait).

**Structures** — `deftype` with no `<:` parent, grouping fields:
```act
deftype mystruct (int<4> a; int<5> b) { }
```
- **Pure structure** = only `int`/`bool`/other pure structs (no channels). Convertible
  to/from `int` (packed **left-to-right**, first field = MSBs) and may have **function
  methods** (see §16) + operator overloading.

**Enumerations:**
```act
defenum myenum { ADD, SUB, MULT };      // ADD=0, SUB=1, MULT=2
x := myenum.SUB;                        // access constants via type name
defenum e2 : int { A, B, C };           // ":int" permits int<->enum assignment (discouraged)
```
> **`defenum` ends with a `;`** (it is a top-level *declaration*, not a body with a
> `{ }`). Omitting the trailing `;` is a parse error in the current parser — unlike
> `defproc`/`defcell`/`deftype`/`defchan`, whose definition ends at its closing `}`
> with no `;`. (`defptype` likewise ends with `;`.)

**Channel type** — implements a built-in `chan`, provides send/receive methods (see §18
for the full `e1of2` example). `self` = the value sent/received; `selfack` = the value
exchanged back (exchange channels).

---

## 5. Templates & parameters

```act
template<pint N>
defproc adder (e1of2 a[N], b[N]; e1of2 s[N]) { ... }

adder<4>  a1;   // a1.N == 4
adder<16> a2;   // full type is adder<16>, NOT just "adder"
```
- Parameters can depend on earlier ones (evaluated left-to-right):
  `template<pint N; preal w[N]> defproc t (...)`.
- **Default (trailing) parameters:**
  `template <pint N; pbool active_high = true> defproc driver(...)`.
  Strict typing: `driver<4>` and `driver<4,true>` are **different types** even though the
  default is `true`.
- Trailing template args may be omitted at the type name: `test<5> x;`.
- `ptype` params pass **types** in; supply with `@Name` at instantiation (see §15).
- No-parameter types are fully `Name<>` (angle brackets optional).
- Group many params with a parameter struct (`defptype`) used as a template type.
- **Non-strict template parameters** (new): separate them from strict ones with `|`.
  Elements of one array may then have different non-strict values:
  ```act
  template<pint W | pint VAL>
  defproc addbuf (chan?(int<W>) L; chan!(int<W>) R) { int<W> x; chp { *[ L?x; R!(x+VAL) ] } }

  addbuf<8,17> mybuf[0..0];   // OK: W is strict, VAL is non-strict
  addbuf<8,18> mybuf[1..1];   // same array, different non-strict value
  ```
  Caveats (verified): only **strict** parameters may appear in the port signature
  (otherwise `Expressions in port parameter list can only use strict template parameters`);
  the array is treated as sparse chunks even when dense; sub-array expressions cannot mix
  element types; non-strict params are allowed on processes only (not on `deftype`,
  `defchan`, `function`, or `interface`). With strict parameters the same declaration
  fails with `Sparse array type error`. A loop such as
  `(i:8: addbuf<8,17+i> mybuf[i..i];)` also works.

Parameters make the language a compile-time metaprogramming system: loops/selections over
`pint`/`pbool` change ports and structure. Because a type body may mutate its own `pint`s,
you can write algorithmic hardware generators (see the stdlib `ortree`/`decoder`).

---

## 6. Connections, arrays, ports

`=` **connects** circuit nodes (symmetric aliasing) and **assigns** parameters
(asymmetric, RHS evaluated). Chained: `a = b = c;`.

```act
bool x, y; x = y;              // alias two nodes
pint p; p = 5; p = q*1+2;      // param assignment (q must already be set)
```
Params are immutable in global/template scope: assigning twice → error
("Setting immutable parameter that has already been set").

**Array connections** — same base type, same #dims, same shape:
```act
bool x[10]; bool y[10..19]; x = y;      // element-wise by lexicographic order
x[3..7] = y[12..16];                    // subranges
```
**Array expressions:**
- Concatenate same-dim arrays: `z = x # y;` (all but leftmost dim must match).
- Reshape / raise dimension with braces: `z2d = {x1d, y1d};`  `x = {x0,x1,x2};`
- Extract rows/cols: `y[1][0..3] = row;`  `y[0..3][1] = col;`
- Either side of `=` may be an array expression.

**Caveat:** you cannot sparse-extend an array *after* it participated in a by-name
connection (the aliased partner's extension would be unspecified); element-wise
connections are exempt. Extending arrays after connections can be O(M·N).

**Port connection (parameter-passing) styles:**
```act
dualrail c(d0, d1, da);     // positional
dualrail c(, d1, );         // skip positions
dualrail c; c(, d1, );      // omit type name (nice inside loops over arrays)
dualrail c(.d1=d1);         // named ports (order-independent)
x[0](.d1=xd1, .d0=xd0);
```

---

## 7. Control flow & syntactic replication

**Syntactic replication** (the universal loop) — `(sym id : range : body)`:
- `range` is `N` (means `0..N-1`) or `lo..hi`.
- `sym` is the separator placed *between* copies (empty, `;`, `,`, `[]`, `&`, `|`, `+`, `*`, `^`).
- **The body of a structural replication ends with `;`** — the last item in the
  replicated body carries a trailing `;`, exactly as each *unrolled* copy would (the
  wiki shows `(i : 9 : b[i].R = b[i+1].L;)` with the `;` inside the parens). The
  separator-between-copies (`sym`) is separate from this body terminator. Dropping the
  trailing `;` in a structural replication is a **parse error** (`Expecting token '.',
  got ')'` or `... 'xsparse_range', got ')'`). For the CHP/HSE/PRS/dataflow *forms*
  below (where `sym` is `;`, `,`, `&`, `|`, `+`, `*`, `^`), the body has **no** trailing
  separator — the separator goes *between* copies only.

```act
(i : 9 : fa[i].co = fa[i+1].ci;)              // core: connections (empty separator)
(i : 1..8 : r[i](in[i], out[i], control); )   // instance + wiring
(& i : 3 : x[i])           → x[0] & x[1] & x[2]      // PRS/expr AND-fold
(| i : N : x[i])           → OR-fold
(+ i : 3 : p[i] + 2*i)     → p[0]+0 + p[1]+2 + p[2]+4  // expression fold (& | ^ + *)
(; i : 4 : x[i] := 0)      → x[0]:=0; x[1]:=0; x[2]:=0; x[3]:=0   // CHP sequential
(, i : 5 : x.d[i]-)        → CHP parallel
```

**Selection (guarded commands)** — used for compile-time structural choice *and* runtime
CHP/HSE control:
```act
[ g1 -> body1
[] g2 -> body2
[] else -> bodyN        // else = "all other guards false"
]
```
Loop form (construction-time while, mutating a `pint` inside a type body):
```act
pint i; i = 0;
*[ i < 10 -> bool x[i..i]; i = i + 1; ]
```

**Recursion** — types may be recursive/mutually-recursive:
```act
template<pint N>
defproc tree (bool a[N]) {
  [ N = 1 -> leaf l(a[0]);
 [] N > 1 -> tree<N/2>   t0(a[0..N/2-1]);
             tree<N-N/2> t1(a[N/2..N-1]);
  ]
}
```
> Note: **types cannot be defined inside a loop body**, but instances/connections/
> sublanguage bodies can, and you can conditionally instantiate.

---

## 8. Expressions & bit-widths

C-like, with these ACT specifics:
- Boolean ops are **single** `&` `|` `~` (NOT `&&`/`||`). `true`/`false` constants.
- Integer arith `+ - * / %`, bitwise `& | ~ ^`, shifts `<<` `>>` (logical) `>>>` (arith).
- Compare `< <= > >= = !=` (note **`=`**, not `==`, for equality in expressions).
- Ternary `(e ? e1 : e2)`: `e` must be Boolean, and `e1`/`e2` must have compatible
  types (both int, both bool, same struct, or same enum).
- Bit extract `x{b..a}` (b ≥ a, both constants after expansion); `x{a}` = `x{a..a}`.
  It also works on a parenthesized expression: `(x+y){3..2}` (new).
- Concatenate `{e1,e2,...}` (bits joined, first = MSBs).
- Conversions: `int(boolexpr)`→0/1; `int(intexpr, w)`→set width (truncate/zero-extend);
  `bool(intexpr)`→false iff 0. Struct↔int: `int(s)`, `mystruct(x)`.
- `bitwidth(x)` → `pint` width of a non-parameter value (use instead of hardcoding widths).
- Fold replication in expressions for `& | ^ + *` (see §7).

**Operator precedence** (high→low):
`~ !` › `* / %` › `+ -` › `<< >> >>> < > <= >= = !=` › `&` › `^` › `|` › `?`

**Run-time bit-width rules** (CHP/dataflow): results never silently lose bits.
| Operation | Result width |
|---|---|
| unary | same as operand |
| `& \| ^`, int-ternary | `max(L,R)` (smaller zero-extended) |
| `+ -` | `1+max(L,R)` |
| `*` | `L+R` |
| `/ >> >>>` | `L` |
| `%` | `R` |
| `<<` | `L + 2^R − 1` |
| concat | sum of parts |
| `x{b..a}` | bits extracted |

> **Footgun:** addition is *not* associative under these rules — `(a+b)+c` and `a+(b+c)`
> can have different widths. And `x-1 ≠ x+(-1)` because `-1`'s minimal bit-pattern is `1`.
> Use `int(expr, w)` to pin widths when it matters. A constant uses the *minimum* bits to
> represent it (negatives are two's-complement-sized). Example: with `int<4> x` and
> `int<8> y`, `y := x - 1` computes a 5-bit `11111` when `x=0`, then zero-extends to 31.
>
> **New warning:** `-Wchp_bw_check:on` flags subtraction/complement results whose width is
> smaller than the enclosing context, e.g.
> `WARNING: Subtraction operation needs bitwidth 8, but has bitwidth 5` for `y := x - 1`.
> It does not check constants such as `x + (-1)`, and is off by default.

Parameter/constant expressions evaluate at expansion time in 64-bit **signed** arithmetic;
`int(realexpr)` is allowed only when the whole thing is a compile-time constant.

Assignment width behavior (CHP): if LHS width `w1`, RHS width `w2`: `w1==w2` bitwise;
`w1<w2` truncates high bits; `w1>w2` zero-extends. int↔bool needs explicit `int()`/`bool()`
(or `X?int(v)` / `X?bool(v)` on receive).

---

## 9. Sublanguage: CHP (and chp-txt)

CHP = guarded-commands + CSP send/receive + parallel composition. `chp { ... }`.

**Basic statements**
| Syntax | Meaning |
|---|---|
| `skip` | no-op |
| `x := E` | assignment |
| `x+` / `x-` | `x:=true` / `x:=false` |
| `X!e` / `X!` | send `e` (blocking, slack 0) / bare sync |
| `X?v` / `X?` | receive into `v` / bare sync |
| `x{4..2} := 4` | bit-slice assignment |

**Composition:** `;` sequential, `,` parallel (higher binding than `;`). Parallel operands
must not have one writing what the other reads. `x+,y+;z-` sets x,y in parallel then z.

> **`;` separates statements; it never terminates one.** The *last* statement inside any
> block — `chp { ... }`, a selection branch after `->`, a loop body `*[ ... ]`, or a
> selection `[ ... ]` — has **no** trailing `;`. Conversely, statements *between* others
> **do** need a `;`, and this includes a whole `*[...]`/`[...]` block that is followed by
> more code. The rule applies recursively at every nesting level:
> ```act
> chp {
>   L?x;                      // ; — another statement follows
>   [ g -> a:=1 [] else -> a:=2 ];   // ; — the loop below follows
>   *[ i<4 -> S; i:=i+1 ];     // ; — the next loop follows
>   *[ i<2 -> T; i:=i+1 ]      // NO ; — last statement in the chp body
> }
> ```
> Inside `*[ i<4 -> S; i:=i+1 ]`, note `S` gets a `;` (more follows) but `i:=i+1` does
> **not** (it ends the loop body).

**Selection / loops**
```act
[ g1 -> S1 [] g2 -> S2 ]        // deterministic: assert ≤1 guard true; waits if all false
[ cond -> skip ]  ==  [cond]    // bare wait
[ g1 -> S1 [] else -> S2 ]      // else = non-blocking
[| g1 -> S1 [] g2 -> S2 |]      // NON-deterministic (needs an arbiter) — explicit thick syntax
*[ g1 -> S1 [] g2 -> S2 ]       // loop: repeat while some guard true; exit when all false
*[ true -> S ]  ==  *[ S ]      // infinite loop
*[ S <- G ]                     // do-while (one guard; runs S at least once)
```
Loop guards may only use **local** variables (no globals, no ports, no probes).

**Probes & channel expressions** (only in *selection* guards):
- `#A` — probe: a communication is pending on `A`. Probe at exactly one end (send xor recv).
- Using a channel *as a value* in a guard, e.g. `[A=3 -> ...]`, includes an **implicit
  probe** (wait for a value, then compare). `A!=3` also waits — it is *not* the logical
  negation of `A=3`.
- **Negated probes** (`~#A`) are inherently non-deterministic/non-monotonic — most
  compilers support them only in limited ways. Convert to negation-normal form to reason.
- Channel value in a non-guard expression (`x := A`) can *fail* if not pending → guard it:
  `[#A]; x := A`.

**Dynamic vs static array indices:** `x[0]` (constant) maps to registers; `x[i]` (runtime
`i`) is a **dynamic array**. Integer dynamic arrays lower to memory, except small arrays
which the core library can rewrite as selection logic (config
`act.decomp.mem_threshold`, default 16). **Dynamic *channel* accesses are now rewritten
automatically** by the ACT core library — `I[c]?d` with runtime `c` elaborates with a
warning (`Dynamic channel arrays are automatically re-written.`), not an error. The
rewrite is the explicit selection below; writing it yourself is still the clearest style,
and it shows the circuit the tool generates (which can be cheaper than a memory for small
arrays). Silence/control the warning with `-Wdynamic_channel_access:off`:
```act
*[ C?c; [ ([] i : N : c = i -> I[i]?d) ]; O!d ]
```

**Exchange & split-phase:** `X!e?v` / `X?v!e` (exchange). `!+`/`!-`/`?+`/`?-` split a
4-phase handshake into its two syncs (2nd half is data-less).

**Simulation-only helpers** (stripped before synthesis):
`log(item, item, ...)` — **not** `printf`: it prints its arguments in order (string
literals verbatim, expressions as values); `%x`/`%b`/`%d`/`%u` set the radix **only** as a
prefix on the string *immediately before* a value. See §17 for the exact rules — this is a
common pitfall. Also `warn(str)`, `assert(expr, str)`, and `log_st("")` /
`log_p(...)` / `log_nl("")` for building one line across calls (the dummy argument is
required by the parser but ignored; see §17).

**chp-txt** — same semantics as CHP, friendlier syntax (one `chp`/`chp-txt` per
process; you cannot have both). Internally `chp-txt` is parsed exactly like `chp`, so the
**`;` is a SEPARATOR, not a terminator** — every block's *last* statement has **no**
trailing `;` (a stray `;` before `}` is a parse error), exactly as in `chp`. This is the
opposite of C/C++, whose syntax `chp-txt` otherwise mimics, so it is the #1 `chp-txt`
footgun:
```act
chp-txt {
  forever {
    recv(L, x);                       // == L?x        (send(X,e) == X!e)        -- ; here
    if (x > 0) { send(R, x) }         // if(G){S} == [G->S [] else->skip]  -- NO ; here
    select { case g1: S1; else: S2 }  // == [ g1->S1 [] else->S2 ]       -- NO ; here
    // arb_select {...} for non-deterministic; while(G){...}; do{...}while(G); wait-for(c)
  }                                  // NO ; after the forever body
}                                    // NO ; after the chp-txt block
```

---

## 10. Sublanguage: HSE

Same syntax as CHP, but **all variables are Boolean** and **no channel actions** — you
manually expand handshakes. `hse { ... }`.
```act
hse { *[ xo+; [xi]; xo-; [~xi] ] }   // 4-phase active handshake on xo/xi
```

---

## 11. Sublanguage: PRS (production rules)

A production rule = `guard -> signal±`. LHS is a Boolean expr; RHS drives a node up/down.
`prs { ... }`. Multiple `prs` blocks compose concurrently.

```act
prs {
  a      -> b-        // inverter (explicit both rules)
 ~a      -> b+
  a & b  -> c-        // NAND pull-down
 ~a | ~b -> c+        //      pull-up
}
```

**Three arrow types:**
- `->`  general rule; you write both up and down networks.
- `=>`  **combinational**: give one rule, ACT generates the complement automatically.
  `a & b => c-` is the whole NAND.
- `#>`  **C-element**: ACT generates the other rule by complementing each *variable*.
  `a & b #> c-` is a 2-input C-element.

**CMOS-implementable** (for `prs2net`): in negation-normal form, all pull-**up** vars are
inverted, all pull-**down** vars un-inverted (p-devices on for low input, n on for high).

**Transistor sizing / flavor / fingers** (inline `<...>`):
```act
a <10> & b <10> -> c-          // widths 10 (dimensionless, scaled by lambda)
a <20,4> -> c-                 // width 20, length 4
a <10,lvt> -> c-               // flavor: svt / lvt / hvt
a <20;2> -> c-                 // 2 fingers (== (a<20>|a<20>) multi-finger)
a <10> & b -> c-               // implicit sizing: b inherits a's size (this rule only)
```
**Gate ordering matters:** rightmost variable = closest to the output node; leftmost =
closest to the rail. ACT preserves your ordering.

**Loops** (replication): `(i:5: x[i] => y[i]-)`; folds `(&i:N: x[i]) => y-`.

**Attributes** on a rule: `[keeper=0; ...] guard -> sig-` (meaning is tool-defined; see §17
& config). Common: `[keeper=0]` disables auto-staticizer, `[iskeeper=1]` marks feedback,
`[keeper=2]`.

**Direct devices / passgates / caps / labels:**
```act
passp <10,4> (gate, source, drain)   // explicit p-device
passn <20,8> (gate, source, drain)   // explicit n-device
cap<10> (n1, n2)                     // explicit capacitor (mixed-signal)
en -> @mid-                          // @label = named internal node (shared networks)
~@mid & a0 -> b0-                    // @label may only be the FIRST var in an AND-chain
```
**Grouping:** `tree { ... }` (share syntactically-common vars), `subckt { ... }` (group
rules into one cell), `prs * { ... }` (**turn OFF** leakage adjustment for the whole
process). Leakage adjustment is ON by default; the `*` disables it. This matters only
when `net.leakage_adjust` is nonzero in the selected technology config
(`$ACT_HOME/conf/<tech>/prs2net.conf`); many technologies set it to 0.

**State-conditioned PRS** (advanced — from stdlib `ideal_arbiter`):
```act
prs <_v> { [keeper=0] _u | v => u- }   // rule evaluated in the context of node _v
```

**Staticizers/keepers** are auto-generated whenever a rule drives a node. If you mix
explicit transistors with rules on the same node you may get an unwanted keeper — disable
with `[keeper=0]`.

---

## 12. Sublanguage: dataflow

Pipelined async circuits described as a static dataflow graph over **channels**.
`dataflow { ... }`, statements separated by `;` (no trailing `;`).

```act
a + b -> c                 // FUNCTION: read a & b, emit a+b on c (implicit 1 buffer)
a + b -> [2] c             // 2 pipeline stages on the function output (slack matching)
a + b -> [4] sum           // buffer/copy: 4 stages (min 1)
a + b -> [4,2] sum         // 4 stages + initial token value 2 on the output
{c} I -> O0, O1            // SPLIT/demux: route I to O[c]; use * to sink a case: {c} I -> *, O
{c} I0, I1 -> O            // controlled MERGE/mux: pick input I[c]
{*} I0, I1 -> O            // deterministic merge (inputs known mutually exclusive)
{|} I0, I1 -> O            // NON-deterministic merge (arbiter); optional ", c" reports choice
c -> *                     // SINK
0 -> zero                  // source (constant)
```
- **Copy/fork is implicit** — reuse the same channel name on the LHS.
- Control/data must be **channels**, not expressions: compute into a channel first
  (`c=0?0:1 -> ctrl; {ctrl} A -> X, Y`).
- Split output side & merge/arbiter input side support replication:
  `{ctrl} l -> (, i : N : out[i])`.
- `dataflow_cluster { ... }` groups elements (shared control hint).
- `order { c < e; ... }` (must be first) tells the optimizer channel `c` is produced before
  `e` is consumed — prevents deadlock from over-eager control merging.

---

## 13. Auxiliary bodies: spec, sizing, refine

### spec — properties/requirements over Boolean signals
```act
spec {
  exclhi(a,b)      // a,b never simultaneously high (excllo = never both low)
  mk_exclhi(a,b)   // FORCE exclusivity in the digital sim model (for arbiter modeling)
  rand_init(x)     // x powers up 0/1 at random
  hazard(_y)       // signal may glitch — informs the simulator
  timing a+ -> c-              // "ticked" edge: a+ this iteration causes c- next iteration
  timing ?s- -> s-            // tick ALL edges leaving s- (prefix ?, same transition both sides)
  timing a+ : b- < c+          // TIMING FORK: after a+, b- happens before c+ (fast:slow)
  timing a+ : b- < [15] c+     // with margin 15 delay units
  timing a+ : b- << [15] c+    // "<<" = tools MAY insert a delay line to satisfy it
  timing a+ : b*- < c+         // * marks a transition from the NEXT iteration
  timing a- #> c+              // DELETE the a- -> c+ edge from the timing graph
}
```
`actsim -m` checks `exclhi`/`excllo`. Violated timing forks are errors in the flow.

### sizing — concise gate sizing (drives the PRS)
```act
prs { in => out- }
sizing {
  unit_n <- 20;      // optional: set unit n-transistor width (lambda)
  p_n_mode <- 1;     // use optimal (asymmetric) p/n ratio for cyclic control logic
  leak_adjust <- 0;  // wiki form for disabling leakage adjustment; see caveat below
  out {-1};          // pull-DOWN of "out" = 1× unit drive (pull-up auto-sized by p/n ratio)
  d {-5,lvt,2 ; +4,lvt,2}   // -pulldown / +pullup: strength, flavor, fingers
  (; i:10: o[i]{-1})        // replication allowed
}
```
Manually sized rules ignore `sizing` (with a warning). Very powerful combined with the
implementation relation (define `INVX1 <: szinv<1>()`, etc.).

> **Leakage-adjustment caveat (verified 2026-12-11).** Upstream docs say setting
> `leak_adjust <- 0` in a `sizing` body turns leakage adjustment off, but in the
> 2026-12 toolchain it did **not**: with a custom `net.leakage_adjust=3`, `prs { }` still
> emitted the longer minimum-length devices (`L=3`), while `prs * { }` correctly emitted
> the normal-length devices. Treat `prs *` as the reliable way to disable it; use the
> `sizing` directive only if you verify the resulting netlist.

### refine — swap an abstract body for a structural one
`refine { <any ACT body> }` provides an alternative implementation (instances/PRS) that
**replaces** CHP/HSE/PRS/dataflow when selected with `-ref=N`. This is the convention
`chp2prs` uses. Without `refine`, listing instances *alongside* a `chp{}` body would mean
"CHP **and** these instances" — usually not intended.
```act
defproc example(...) {
  chp { *[ L?x; R!x ] }
  refine { inst1 i1; inst2 i2; /* connections */ }   // pick via -ref=1
}
```
Nested `refine { refine { } }` decrements the level; `refine<2> { }` == two levels and
*replaces* the level-1 refinement. Refinement overrides: `refine<2> +{ e1of2 l; } { ... }`.

---

## 14. Implementation relation & overrides

`tA <: tB` means **tA implements tB** (tA is more detailed; usable wherever tB is).
Not subtyping — different implementations of the same parent are **not** interchangeable
(a `d1of4` `int<2>` cannot connect to a `d2x1of2` `int<2>`).

- **Ports extend:** `defproc type2 <: type1 (bool c)` → type2 has type1's ports **plus** `c`.
- **Templates extend**, with *pre-specified* vs *definable* params:
  `defproc type2 <: type1<4> (...)` fixes type1's `N=4`; new params come first, remaining
  definable parent params follow. Duplicate param names across parent/child → error.
- **Body is the union** of parent + child. Classic use: abstract CHP parent, concrete PRS
  child:
  ```act
  defproc buffer (chan?(enum<2>) l; chan!(enum<2>) r) { enum<2> x; chp { *[ l?x; r!x ] } }
  defproc wchb <: buffer () { prs { ... } }   // a specific circuit for the same buffer
  ```

**Overrides** `+{ ... }` — replace a parent's port/local type with an implementation of it:
```act
defproc buffer (chan?(enum<2>) l; chan!(enum<2>) r) { enum<2> x; chp { *[ l?x; r!x ] } }
defproc wchb <: buffer()
+{ e1of2 l, r; }        // l,r were chan(enum<2>) in parent; now the concrete e1of2 channel
{ prs { ... } }
```
Rules: overridden names must exist in parent; must be user-defined types; no array
specifiers or direction flags in the block (direction inherited); whole array overridden if
the parent name was an array; conditional/templated instances are checked-for-existence
before applying. Add *extra* template params to an instance with `type<...>+ id;`.

**Variant overrides** (new) — when a parent process has **non-strict** template params,
an implementation can provide different bodies for specific non-strict values. Put the
variants after the implementation's `{ ... }` body:
```act
template<pint W | pint VAL>
defproc addbuf (chan?(int<W>) L; chan!(int<W>) R) { int<W> x; chp { *[ L?x; R!(x+VAL) ] } }

defproc impl_addbuf <: addbuf() {
  /* default implementation */
}
| addbuf<W,4> => { /* overrides when VAL = 4 */ }
| addbuf<W,8> => { /* overrides when VAL = 8 */ }
```
Each variant body is a normal ACT body (instances/locals/etc.) merged only for matching
non-strict parameter values; the `|` is the variant-selection syntax. This is how you give
array elements with different non-strict params different implementations.

> **The parent port type must be one the override *implements*.** In the installed
> stdlib, `e1of2 <: e1of<2> <: chan(enum<2>)` — so the override `+{ e1of2 l, r; }` is
> only legal against a parent port typed `chan?(enum<2>)` / `chan!(enum<2>)` (or the
> direction-less `chan(enum<2>)`), **not** `chan?(bool)`. The upstream wiki says
> `e1of2` “implements a `chan(bool)`” loosely; in the real type lattice it implements
> `chan(enum<2>)` (and `enum<2> ≡ int<1>`), so a `chan?(bool)` parent port rejects the
> override with `Illegal override; the new type doesn't implement the original. Original:
> chan(bool)?  New: e1of2`. Write the parent with `chan?(enum<2>)` (and an `enum<2>`
> local for the CHP value) to match.

---

## 15. Interfaces & ptype

**Interface** = a named port signature a process can *export*, enabling generic
constructors.
```act
interface linearchain (bool? in; bool! out);

defproc proc1 (bool? a; bool! b) :> linearchain { in -> a, out -> b } { ... }
//                                 ^export       ^map interface port -> real port
```
Interfaces may be templated and may declare method prototypes (function/macro) — method
names cannot be remapped:
```act
export template<pint N> interface policy() {
  methods { function idx() : int<N>; macro update(int<N> v); }
}
```

**`ptype`** = a type-valued parameter constrained by an interface; pass with `@Name`:
```act
template<pint W, M> interface bitslice (e1of2? rin[W]; e1of2! rout[W]; e1of2? in[M]; e1of2! out);

template<pint N, M, W, ptype(bitslice<W,M>) t>
defproc build_dpath (...) { t x[N]; /* connect a generic array of "t" */ }

defproc onebit (...) :> bitslice<1,2> { in->in, rin->rin, out->out, rout->rout } { ... }

defproc ripple_adder (...) {
  build_dpath<32,2,1,@onebit> dp;   // @onebit passes the process type in
}
```

---

## 16. Functions (internal & external)

**Function** — body is CHP, return value via `self`:
```act
function f (pint x) : pint { chp { self := x + 1 } }

function isnegative (int<8> x) : bool { chp { self := bool(x{7}) } }  // callable from CHP
```
Two flavors: **all-parameter** functions (evaluated at expansion, become constants) and
**all-data** functions (treated as CHP; inlined/shared). Functions are **side-effect free**
(cannot mutate struct members — use macros for that). Local aux vars allowed. Can be
templated (`template<pint W> function ...`).

**Structure/method chaining** works: `a := s.addone().getsum();`.

**Operator overloading** on **pure structures** — define specially-named function methods:
`plus minus mult div mod uminus and or xor lsl lsr asr lt gt le ge eq ne not`.
See `math/fxp.act` (`fixpoint<A,B>`, Q(A,B) format) for a full worked example.

**Macros** — CHP *fragments* substituted in place (may have side effects), any user type:
```act
defproc stack (chan(int) in; chan(int) out) {   // directionless: see note below
  int x;                        // locals/instances/connections first...
  chp { *[ in?x; out!x ] }      // ...then the language body...
  methods {                     // ...and `methods` MUST be the last item in the body
    macro push(int val) { in!val }             // or: chp-txt { send(in,val) }
    macro pop(int res)  { out?res }
  }
}
// use from another process:  stack s; s.push(5);  s.pop(x);
```
> **Methods and macro calls (verified).** `methods { ... }` is only accepted at the very
> end of a `defproc`/`defcell` body (the grammar is `{ def_body [methods_body] }`); putting
> a `chp { }` after `methods` is a parse error. Macros are invoked **on an instance**
> (`s.push(5)`), not bare and not via `self` — `self.push(5)` reports "The identifier
> `self` does not exist in the current scope", and a bare `push(5)` reports "missing a
> method name".

> **Macro scope is restricted — this is a real footgun (verified against actsim).** A
> macro body may reference **only (a) its own parameters and (b) the enclosing type's
> ports/members** — the `in`/`out` ports above. It **cannot** read or write the process's
> *local* variables (the ones declared in the `defproc` body for its `chp`), and it
> **cannot declare its own temporaries** — there is no place to put local `bool`/`int`
> declarations inside a `methods { macro ... }` fragment. Touching a process local from a
> macro makes the simulator complain about an undefined/inaccessible variable at that
> access. So any scratch/typed state a macro needs must be **threaded through its
> parameter list**.
> - Macro **parameters are effectively by-reference**: a macro may *write* them
>   (`macro pop(int res) { out?res }` stores into the caller's variable) and mutate struct
>   fields of a passed-in argument (`a.base := 0`). Pass in the caller's own locals and let
>   the macro fill them.
> - **Structs (`deftype`) can have macros too.** A `deftype` macro can touch the
>   struct's own data members + its params. Note that a `deftype` *can* in fact declare
>   channel-type fields (the wiki's "data types can only have data ports" rule applies to
>   the *data-type* category, i.e. types that implement a built-in `int`/`bool`), so a
>   struct macro *can* reference a channel field of its own struct — but only if that
>   channel was declared as a member of the struct (not the enclosing process's locals).
>   The reliable pattern when a macro must communicate over a channel is still to put it
>   in a `defproc` (which owns the channels as ports) and pass any scratch state through
>   the macro's parameter list.
> - **Channel directions are seen from the caller.** In a macro invoked as
>   `instance.m(...)`, a `chan?(T)` port cannot be used for `?`+receive and a `chan!(T)`
>   port cannot be used for `!`+send; actsim reports `Receive operation on an output
>   channel` / `Send operation on an input channel`. The workaround is to declare the
>   channel **directionless** (`chan(int) c`) in the owning process, or reverse the
>   directions in the macro body. Directionless internal channels and ordinary `bool`
>   ports work normally.

**External functions** — declared, not defined; implemented in C, loaded from a `.so`:
```act
function myextfunc (pint a) : pint;            // param-only: eval at expansion
function myextfunc2 (int<4> a) : int<5>;       // circuit args: sim-only, NON-synthesizable
```
C prototype for param fns: `long f(int nargs, long *args)`. For circuit fns include
`<act/actsim_ext.h>` and use `struct expr_res { unsigned long v; int width; }`. Map names in
a config file (`begin act/begin extern` for param fns; `begin sim` for circuit fns). Build:
`gcc -shared -DPIC -fPIC -c x.c -o x.os && gcc -shared -Wl,-x -o libpath.so x.os`.
Used e.g. for file I/O and reference models (see `actsim` `simlib/`, and stdlib `rom`'s
`read_rom`/`close_rom`).

---

## 17. Debugging & logging

**Construction-time (parameter/elaboration) debugging:**
```act
{ x = 8 };                         // assertion; fails elaboration if false
{ x = 8 : "message" };             // with message
{ a !== b : "connected!" };        // assert a,b NOT connected at this point
{ a === b : "not connected!" };    // assert a,b connected at this point
${ "i has value ", i };            // verbose log (shown with -Vconfig)
```
**Run-time (simulation) debugging** — inside `chp` (all stripped before synthesis):
- `log(item, item, ...)` prints ONE line. It is **not** `printf` — there is no positional
  substitution. Arguments are emitted in order: **string literals print verbatim**,
  **expressions print their value** (booleans as `0`/`1`; default radix is decimal).
- `warn(str)` prints a warning. Only string literals are printed; an expression argument
  is replaced by the literal text `[cannot print expressions]` (use `log` if you need the
  value). `assert(expr, rest...)` checks the first argument and, if false, prints the
  remaining arguments as a message and breaks/exits per the warning mode.
- `log_st(dummy)` starts a line (prints the standard prefix), `log_p(item, ...)` appends
  (same syntax as `log`, no trailing newline), and `log_nl(dummy)` ends the line. Both
  `log_st` and `log_nl` **require one dummy argument** (e.g. `log_st("")`,
  `log_nl("")`) because the parser needs at least one argument; the dummy's contents are
  ignored. Verified: `log_st("line: ")` prints the prefix only (not `line: `), while
  `log_p("A", a, "B")` appends `A<a>B`; `log_nl("!")` prints only the newline.
  ```
  log_st(""); log_p("value=", v); log_nl("")
  ```

**Radix control in `log`/`log_p` — the #1 logging pitfall (verified against actsim).**
`%x` (hex), `%b` (binary), `%d` (signed), `%u` (unsigned) are **radix-mode prefixes**,
recognized ONLY at the very **start of a string-literal argument** (the leading two chars,
which are consumed and not printed). They are **not** inline placeholders:
- A `%x` in the *middle* of a string prints **literally**, and every value is just
  concatenated at the end: `log("write %x at %d", w, a)` prints the text `write %x at %d`
  then `<w><a>` glued together, both decimal — almost never what you want.
- The radix applies to the value(s) that come **immediately after the same string that
  carries the prefix**. A *standalone* `"%x"` argument, or a `%x`-prefixed string followed
  by another plain string before the value, does **not** reliably take effect (the value
  prints decimal). **Rule: attach the prefix to the non-empty string right before each
  value**, and repeat it before the next value.
```act
log("write ", w, " at ", a)             // all decimal — simplest, always correct
log("%xwrite 0x", w, "%d at ", a)       // w hex, a decimal   ✓
log("%xw=0x", w, "%x r=0x", r)          // BOTH hex → repeat %x before each value ✓
log("%x", "w=0x", w)                    // ✗ standalone "%x": w prints DECIMAL
log("w=0x%x", w)                        // ✗ "%x" mid-string prints literally; w decimal
```

> **Warning controls (new/refreshed).** ACT tools accept `-Wname:on` / `-Wname:off`
> (comma-separated names allowed, `all:on`/`all:off`). Relevant names:
> `lang_subst` (the "substituting chp model" warning, on by default),
> `dynamic_channel_access` (auto-rewrite warning, on by default),
> `chp_bw_check` (subtraction/complement width check, off by default),
> `empty_select`, `no_local_driver`, `shadow`, `dup_pass`, `double_expand`.
> Also `-Dname=value` defines a global `pint`/`pbool`, and `-T<tech>` is attached
> (`-Tsky130`, not `-T sky130`). `$ACT_STD_CMDLINE` injects standard options into every
> ACT-tool invocation.

**Attributes** (tool-defined, listed in config):
```act
prs { [attrib1=v1; attrib2=v2] a & b -> c- }   // production-rule attributes
bool a;  a @ [sigtype = SIG_POWER];            // instance attributes
```

---

## 18. Standard library tour

The standard library is normally installed under `$ACT_HOME/act`, on the default
search path — no `make install` needed. (The sources live at `act-reference/stdlib/`,
refreshed to upstream commit `b35bc2e` 2026-11-26, if you want to read them; to install
into a different `$ACT_HOME`, run `make install` there.) Import what you need via
`import std::data; import std::channel;` etc. — see each dir's `_all_.act`. Full offline
copy: `act-reference/stdlib/`. Some ACT-flow installs also include extras not in the
upstream stdlib repo: `$ACT_HOME/act/sim/` (sources/sinks/scoreboards/rand/file) and
`$ACT_HOME/act/syn/`.

### `globals.act` (Global namespace)
```act
pint SIG_POWER=0, SIG_GROUND=1, SIG_RESET=2;
bool Vdd, GND, Reset;
Vdd @ [sigtype=SIG_POWER]; GND @ [sigtype=SIG_GROUND]; Reset @ [sigtype=SIG_RESET];
```
`spreset.act` adds series/parallel reset `fReset`/`sReset` and connects `sReset = Reset`.

### `std::data` (`std/data.act`) — DI data encodings
- `d1of<N>` : 1-of-N code implementing `enum<N>`, `bool?! d[N]`, `exclhi(d)`, set/get.
- `d1of2` : adds named `t`/`f` rails (`d[1]=t`, `d[0]=f`). `dualrail <: d1of2`.
- `Mx1of2<M>` : M-bit dual-rail (`dualrail d[M]`) implementing `int<M>`.

### `std::channel` (`std/channel.act`) — DI + bundled-data channels
Naming: `e`=enable, `a`=ack, `v`=valid field, `r`=resets holding a token. Push channels
(active sender, passive receiver) unless `pull_`. Families:
- `e1of<N>`, `er1of<N>`, `ev1of<N>`, `evr1of<N>` and 2-wide `e1of2`/`ev1of2`/... (enable-based).
- `a1of...` (ack-based), `pull_1of...`/`pull_v1of...` (pull), `e/a/pull_ Mx1of2<M>` (multi-bit DI).
- Bundled data: `bd<M>`/`rbd<M>` (`.d[M]`, `.r`, `.a`; timing fork `a- : d* < r*+`),
  `bdbool`, `bd_memaddr<M>` (mem interface: 0=write/1=read/2=RMW), `pull_bd`, transition-
  signalling `ts_bd`/`ts_bdbool`, four-state `ledr`/`xledr`.

This file is the canonical example of writing `defchan` with all methods. The full
method set lives in `gen_e1of` (the `e1of<N>`/`e1of1`/`e1of2`... names are thin
inheritance shortcuts). Abbreviated:
```act
template<pbool reset; pint V; pint N>
defchan gen_e1of <: chan(enum<N>) (std::data::d1of?!<N> d; bool!? e) {
  methods {
    send_init { ... }  set { ... }  send_up { [~e] }  send_rest { ...; [e] }
    recv_init { e- }   get { ... }  recv_up { e- }     recv_rest { ...; e+ }
    recv_probe = (|i:N:d.d[i]); // send_probe = (...) for passive-sender channels
  }
}
export defchan e1of <: gen_e1of<false,0> () { }
export defchan e1of2 <: e1of<2> (bool?! t, f) { d.d[0]=f; d.d[1]=t; }  // no new methods
```
Method roles: send = `set` (drive data / indicate ready) → `send_up` (sync) → `send_rest`
(finish handshake); receive = `get` (read value, may peek) → `recv_up` (sync) → `recv_rest`;
`send_init`/`recv_init` for reset; `send_probe`/`recv_probe` are **expressions**.

### `std::func` (`std/func.act`) — parameter & data functions
- Param: `pow(n,m)`, `ceil_log2(a)`, `max(a,b)`, `min(a,b)`.
- `std::bit`: `repeat<N,W>`, `sign_extend<W,W2>`, `rol<W>`, `ror<W>`, `find_msb_pos<W>`,
  `popcount<W>`.
- LFSRs: `fib_lfsr<W,N,taps>`, `galois_lfsr<W,N,taps>`.

### `std::gates` (`std/gates/`) — parameterized gate trees
`ortree<N,invert>`, `andtree<N,invert>`, `ctree<N,invert>` (completion C-element tree),
`xortree<N,invert>` (now built from `std::cells::XOR2X1`), `sigbuf<N>`/`sigbufa<N>` (1→N
buffer with fanout-based sizing), and `decoder<K>` (K→2^K, recursively split). These are
the best examples of
**algorithmic hardware generation** (mutating `pint`s, dynamically extending `bool tmp[]`,
emitting `prs`+`sizing` in loops).

### `std::cells` (`std/cells.act`) — technology-independent standard cells
`INVX1/2/4/8`, `BUFX2/4`, `NAND*/NOR*/AND*/OR*`, `XOR2X1`, `MUX2X1`, `AOI*/OAI*`, `MAJ3X1`,
`HAX1`/`FAX1` (half/full adder), `TBUF*`, `TIEHI/TIELO`, `CLKBUF*`. As of the 2026-11
stdlib refresh the cells use plain `prs { ... }` and rely on the default leakage
adjustment (no more `prs *`), and `LATCHLO`/`LATCHHI` are now `defcell`s (the old
process-based versions are commented out for reference). Great template for the `defcell`
+ `prs` + `sizing` + implementation-relation (`szinv<nf>`) idiom.

### `std::arb` (`std/arb.act`) — non-deterministic selection
`buf_arbiter`, `ideal_arbiter` (Seitz cross-coupled NANDs + filter, `mk_excllo`), and
`arbiter<N,M>` — a CHP process that converts a nondeterministic choice into deterministic
"primed" channels:
```act
*[[| #A -> Ap!A; A?   []  #B -> Bp!B; B?  |]]
```

### `std` memory (`std/mem.act`)
`ram<N,W>` (0=write/1=read/2=RMW), `rom<ID,N,W>` (loads content via external
`read_rom`/`close_rom`). Note the do-while init loop:
`*[ m[a] := read_rom(ID); a := a+1 <- a != 0 & a < N ];`.

### `std::io` (`std/io/iomux.act`)
`funnel<N,W>` (N W-bit inputs → one `W+log N` channel tagging the source),
`horn<N,W>` (inverse demux). Canonical non-deterministic merge + tag idiom:
`*[[| ([]i:N: #in[i] -> in[i]?x; y:=i; out!{x,y}) |]]`.

### `std::delay_elements` (`std/delay_lines.act`), `math::*` (`math/`)
Delay buffers with timing specs; `math::carry_save_adder<N>`, `math::fixpoint<A,B>`
(operator overloading), `math::sint<W>` (signed int built on fixpoint), misc helpers.
The 2026-11 refresh added `fixpoint::eq` so `=` on `fixpoint`/`sint` compares values
(previously only `ne`/ordering were available).

---

## 19. Idioms cookbook

**Pipeline buffer (1-place FIFO):**
```act
defproc buffer (chan?(int) in; chan!(int) out) {
  int x;
  chp { *[ in?x; out!x ] }
}
```

**Source / sink test bench:**
```act
defproc source (chan!(int) out) { int i; chp { i:=0; *[ i<10 -> out!i; i:=i+1 ] } }
defproc sink   (chan?(int) in ) { int i; chp { *[ in?i; log("got: ", i) ] } }
defproc test () {
  source src; buffer b; sink snk;
  src.out = b.in;  b.out = snk.in;      // wire the pipeline
}
```

**Ripple structure via replication + carry chain:**
```act
template<pint N>
defproc adder (e1of2 a[N], b[N]; e1of2 s[N]) {
  fulladder fa[N];
  ( i : N-1 : fa[i].a=a[i]; fa[i].b=b[i]; fa[i].s=s[i]; fa[i].co=fa[i+1].ci; )
  zerosource z; bitbucket w;
  fa[0].ci = z.x;  fa[N-1].co = w.x;
}
```

**Non-deterministic merge (mutually-exclusive fast path shown too):**
```act
*[ [| #A -> A?x [] #B -> B?x |]; OUT!x ]     // needs arbiter
*[ [  #A -> A?x []  #B -> B?x ]; OUT!x ]     // if A,B guaranteed exclusive → cheaper
```

**Dynamic channel-array access (must make index constant):**
```act
*[ C?c; [ ([] i : N : c = i -> I[i]?d) ]; O!d ]
```

**Recursive tree generator** (see §7) and **algorithmic PRS generator** (see stdlib
`ortree`) — mutate `pint`s in a `*[ ... ]` construction loop and grow `bool tmp[]`.

**Concise cell via implementation relation + sizing:**
```act
defproc inv (bool? A; bool! Y) { prs { A => Y- } }
template<pint nf> defproc szinv <: inv() {
  [ nf=0 -> sizing { Y {-1} } [] else -> sizing { Y {-2*nf,svt,nf} } ]
}
defcell INVX1 <: szinv<0>() { }
defcell INVX4 <: szinv<2>() { }
```

**Data type with set/get** and **channel with full method set** — see `std/data.act`,
`std/channel.act` (copied under `act-reference/stdlib/`).

---

## 20. Gotchas & footguns

- **Equality is `=`, not `==`**, in ACT expressions/guards. Boolean and/or are single
  `&`/`|` (not `&&`/`||`).
- **Semicolons are SEPARATORS, not terminators — *inside* CHP/HSE/dataflow &
  the `sym`-sep forms of replication (`;`,`,`,`&`,`|`,`+`,`*`,`^`).** The *last* statement
  in such a body (or a `[ ]`/`*[ ]`/`( )` block) has **no** trailing `;` — a stray `;`
  right before `]`, `)`, or `}` is a parse error. But a statement *followed* by more
  code **does** need a `;`, including a whole `*[...]`/`[...]` block:
  `*[...loop1...]; *[...loop2...]`. `(; i:4: x[i]:=0)` likewise emits no trailing `;`.
  **`prs`/`spec` use *whitespace* (newline) between sibling rules/directives** — neither
  `;` nor `,` is accepted between them; `sizing`, like CHP/dataflow, uses `;` as a
  separator with no trailing `;`.
  **Exception: a structural replication `(i:N: <stmts>)` in a `defproc` body keeps the
  trailing `;`** on its last statement (see §7).
- **The `defproc` *structural* body uses the OPPOSITE rule: `;` is a C-style TERMINATOR.**
  Every instance decl, connection, and local declaration ends with `;` — *including the
  last one*. But a language/construction sub-block (`chp{}`, `prs{}`, `[ ]`, `*[ ]`, `( )`)
  takes **no** trailing `;`. So `foo a; a.x = b.y; chp { *[...] }` has three `;` on the
  structural items and none after the `chp` block. (See §4.)
- **A parameterless process still needs empty `()`**: `defproc tb () { ... }`, never
  `defproc tb { ... }` (parse error). Instantiating a no-param type is fine bare (`Foo f;`),
  but the *definition* must carry the `()`.
- **`methods { ... }` must be the LAST item in a process/cell body** (after locals,
  instances, connections and `chp`/`prs`/`hse` blocks). Putting `chp` after `methods` is a
  parse error. Invoke macros on an instance (`s.push(x)`), not bare and not via `self`.
  A macro can reach only its parameters + the owning type's ports/members, cannot declare
  temporaries, and sees channel directions from the caller's perspective (use a
  directionless `chan(T)` if it needs both directions). (See §16.)
- **Channel payload parens are mandatory**: `chan?(T)` / `chan!(T)`, including
  `chan?(int<W>)` and `chan?(some_enum_t)`. `chan?T` or `chan!int<W>` (no parens) is a
  parse error. In the current parser **even the bare defaults `chan`/`chan!`/`chan?`
  (payload omitted) do not parse** — always write the payload, e.g. `chan(int)` for the
  default-width channel.
- **Port list separators:** `;` separates groups of *different* types; `,` separates
  same-type names; there is **no trailing separator** after the last port
  (`... int<4> b)`, not `... int<4> b;)`). A missing `;`/`,` between ports (e.g. two
  `chan!(bool)` lines with no separator) is a parse error.
- **Selection `[ ... ]` is a control statement, not a grouping construct.** To group a
  sequence in a guard branch, just write `S1; S2` after `->`; don't wrap it in another
  `[ ... ]` unless you mean a nested selection with guards.
- **A selection blocks (waits) when all guards are false** — the classic hang. A
  *single-guard* selection on a local boolean, e.g. `[is_read -> ...]` with no `else`,
  deadlocks forever when the guard is false, because nothing external can change it; actsim
  reports `Warning: all guards false; no probes/shared vars`. If a branch is *optional*,
  make it non-blocking: `[ g -> S [] else -> skip ]`. Reserve a bare blocking wait `[g]` for
  when `g` depends on a channel/probe/shared var that can actually change.
- **Bit-width arithmetic**: `+`/`-` grow width by 1, `*` sums widths, `<<` is huge; addition
  is non-associative; `x-1 ≠ x+(-1)`. Pin widths with `int(expr, w)`.
- **Immutable params**: global & template `pint`/`pbool` can be set once. Order of
  initialization is left-to-right; don't forward-reference (`pint a=c, c=5;` fails).
- **`else` after a channel probe/expression** is subtle — `A!=3` still waits for a pending
  value; it's not the logical negation of `A=3`.
- **`log()` is not `printf`.** No positional substitution — args print in order (strings
  verbatim, expressions as values). `%x`/`%b`/`%d`/`%u` are radix prefixes that work only at
  the **start of the string immediately before a value** (`log("%xv=0x", v)`); a `%`
  mid-string prints literally, and a standalone `"%x"` arg is ignored. Repeat the prefix
  before every value you want in that radix. `log_st("")`/`log_nl("")` need a dummy
  argument (ignored); `log_st` only prints the prefix. (See §17.)
- **Loop guards** in `*[...]` may only use local variables (no globals/ports/probes).
- **Macros can't see process locals or declare temporaries** — a macro body reaches only
  its own **parameters** + the enclosing type's **ports/members**. Referencing a `defproc`
  local from a macro makes actsim flag an inaccessible variable; thread any scratch state
  through the parameter list (params are by-reference, so the macro can fill them). Struct
  macros can touch their own struct's data members (and, if the struct declares channel
  fields, those) but still can't reach the enclosing process's locals. (See §16.)
- **Dynamic channel arrays are auto-rewritten, not illegal** (since the 2026 build):
  `I[c]?d` with runtime `c` elaborates with a `Dynamic channel arrays are automatically
  re-written.` warning; silence with `-Wdynamic_channel_access:off`. Small dynamic int
  arrays may also be rewritten as selection logic instead of memory
  (`act.decomp.mem_threshold`, default 16); larger ones lower to memory.
- **Strict vs non-strict template params**: array elements must share all **strict**
  params; only params after `|` may differ. Non-strict params cannot appear in ports and
  are process-only. With strict params, differing elements give `Sparse array type error`.
- **Strict typing**: `driver<4>` ≠ `driver<4,true>` even with a matching default. `enum` ≠
  `int` unless declared `defenum e : int`.
- **Leakage adjustment is ON by default**; `prs * { ... }` turns it OFF for the whole
  process. (The `sizing { leak_adjust <- 0; }` form documented upstream did *not* disable
  it in the 2026-12 toolchain; prefer `prs *`.) It only changes devices when the selected
  technology config has a nonzero `net.leakage_adjust`.
- **`-T<tech>` takes its argument attached** (`-Tsky130`); `-T sky130` is parsed as no
  technology and fails with `Could not open configuration file 'global.conf'`. Netlist
  tools otherwise default to `generic`; you do *not* need to export `ACT_TECH`.
- **Different implementations of one type don't connect** (linear `<:` chain required).
- **Sparse-extending a by-name-connected array is forbidden**; extend before connecting or
  use element-wise connections.
- **Mixing explicit transistors with PRS** on a node may spawn an unwanted keeper — use
  `[keeper=0]`.
- **`refine` vs bare instances**: instances next to a `chp{}` mean "both". Put the
  structural alternative in `refine { }`.
- **PRS gate ordering is preserved** — rightmost var is nearest the output node.

---

## 21. Cheat-sheet

```
DECLARE           bool a;  int<8> x;  enum<4> e;  chan(int<8>) c;  pint N;
DIRECTION         bool? in;  bool! out;  chan?(T) rx;  chan!(T) tx;   // payload parens REQUIRED
TYPES             defproc P(...) {}   defcell C(...) {}   deftype D <: int<8> (...) {}
                  defchan Ch <: e1of<2> (...) {}   defenum E {A,B};   defptype PS(pint a;)
TEMPLATE          template<pint N; pbool f = true> defproc P(...) {}      instance: P<4,false> p;
                  non-strict: template<pint W | pint VAL> ...   // array may mix VAL values
INSTANTIATE       P p;   P p(a,b,c);   P p(.x=a,.y=b);   P arr[8];
PUNCTUATION       header: ports ; or , separated, NO trailing sep;  defproc needs () even if empty
                  body: inst/conn/decl each end with ;  |  sub-blocks chp{}/prs{}/[ ]/*[ ] take NO ;
                  methods { ... } goes LAST in a process body
  inside chp/hse/dflow & sym-sep replication: ; SEPARATES stmts (last stmt none)
                  prs/spec: whitespace between rules (no ; or ,)  | sizing: ; sep, no trailing
                  structural replication (i:N: <stmts>;): KEEPS trailing ;
CONNECT           a = b;   x[3..7] = y[0..4];   z = x # y;   z2 = {x,y};
REPLICATE         (i:N: body)  (;i:N: s)  (,i:N: s)  (&i:N: e)  (|i:N: e)  (+i:N: e)
SELECT/LOOP       [ g->S [] else->S ]     [| g->S |]     *[ g->S ]     *[S<-G]     [cond]
CHP               x:=E   x+  x-   X!e   X?v   #A(probe)   log(...)   assert(e,s)
                  ; SEPARATES stmts — last stmt in a block/branch/loop has NO trailing ;
                  dynamic channel I[c]?d: auto-rewritten (warning), -Wdynamic_channel_access:off
EXPR              & | ~ ^   + - * / %   << >> >>>   < <= > >= = !=   (c?a:b)
                  x{b..a}  {e1,e2}  int(b) int(x,w) bool(x)  bitwidth(x)
PRS               a&b -> c-    a&b => c-(comb)    a&b #> c-(C-elt)    a<w,l,flavor;fingers>
                  @label   passp/passn(g,s,d)   cap(n1,n2)   [keeper=0]   prs * { }   prs <s> { }
DATAFLOW          a+b -> c   [n]/[n,init] buffers   {c} I->O0,O1   {c} I0,I1->O   {|}/{*}   c->*
SPEC              exclhi/excllo  mk_exclhi  rand_init  hazard  timing a+:b-<[m]c+  timing a+->c-
SIZING            unit_n<-W; p_n_mode<-1; sig{-1};  sig{-5,lvt,2 ; +4,lvt,2}
                  leak default ON; `prs *` disables it (sizing leak_adjust<-0 unreliable here)
IMPL/OVERRIDE     defproc Q <: P () +{ e1of2 l; } { }
                  variant: after impl body: | P<A,4> => { ... }  (non-strict params only)
INTERFACE/PTYPE   interface I(...);   defproc P(...) :> I { a->x } {}   ptype(I) t;   @P
FUNC/MACRO        function f(pint x): pint { chp { self:=x+1 } }   macro m(int v) { in!v }
DEBUG(elab)       {x=8:"msg"};   {a===b:"?"};   {a!==b:"?"};   ${ "log", i };
DEBUG(sim)        log("%xv=0x", v, "%d n=", n)   // NOT printf: %x/%b/%d/%u prefixes the string BEFORE a value; text verbatim
                  warn(s)   assert(e,s)   log_st("")/log_p(...)/log_nl("")   |  [g->S []else->skip]
NAMESPACE         namespace N { export defproc ... }   import "f.act";  import a::b;  open N;
GLOBALS           bool Vdd, GND, Reset;   (from stdlib globals.act)
```

---

## 22. Appendix: re-fetching docs

DokuWiki raw export:
`https://avlsi.csl.yale.edu/act/doku.php?do=export_raw&id=<ns:page>`.

Language pages: `language:{start,introduction,types,types2,impl,interface,connections,`
`expressions,controlflow,debugging,namespaces,attributes,syntacticreplication}`,
`language:types2:{proc,data,chan}`, `language:langs:{start,chp,hse,prs,dflow,refine,`
`sizing,spec}` (note: dataflow's slug is **`dflow`**). Stdlib docs: `stdlib:start`,
`std:`, `math:`, `globals`. Refresh the library with
`git clone --depth 1 https://github.com/asyncvlsi/stdlib` (current upstream commit at the
2026-12-11 refresh: `b35bc2e`).

Mirrored tool/config pages (raw DokuWiki under `act-reference/wiki/`):
`tools:{start,actsim,prsim,prs2sim,netgen,chp2prs}`,
`stdoptions:start`, `config:{start,netlist}`. Note the prs2net page is
`tools:netgen` (`tools:prs2net` does not exist). **`prsim` is deprecated upstream** and
reads a `aflat`-produced `.prs` file, not a `prs2sim` `.sim` file.

Other useful (not yet mirrored) topic namespaces referenced by the docs: `asic:` (cells,
timing), `intro_example:` (name mangling), `.interact:` (interactive ASIC flow).
