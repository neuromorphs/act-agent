# ACT reference material (offline mirror)

Supporting material for [`../ACT_GUIDE.md`](../ACT_GUIDE.md). Start there — this folder
is the raw source it was distilled from, kept locally so future sessions don't need network.

## `wiki/`
Raw DokuWiki markup for every ACT **language** page, fetched from
`https://avlsi.csl.yale.edu/act/doku.php?do=export_raw&id=<page>` on 2026-07-06.
Filenames encode the page id with `:` → `__`, e.g.
`language__langs__chp.txt` = `language:langs:chp`.

Pages included: start, introduction, types, types2 (+proc/data/chan), impl, interface,
connections, expressions, controlflow, debugging, namespaces, attributes,
syntacticreplication, and langs: start/chp/hse/prs/dflow/refine/sizing/spec.

To refresh or add a page (Node ≥18):
```sh
node -e 'const id=process.argv[1];fetch(`https://avlsi.csl.yale.edu/act/doku.php?do=export_raw&id=${id}`,{headers:{"User-Agent":"Mozilla/5.0"}}).then(r=>r.text()).then(t=>process.stdout.write(t))' "language:langs:prs" > wiki/language__langs__prs.txt
```
(If the output begins with `<!DOCTYPE`, the page id was wrong / doesn't exist — note that
the dataflow page's slug is `dflow`, not `dataflow`.)

## `stdlib/`
Full clone of https://github.com/asyncvlsi/stdlib (`.git` removed). The most instructive
files:
- `std/channel.act` — canonical `defchan` with the full method set (send/recv/init/probe).
- `std/data.act` — `deftype` with `set`/`get` (`d1of`, `d1of2`, `dualrail`, `Mx1of2`).
- `std/gates/treegates.act`, `std/gates/decoder.act` — algorithmic/recursive hardware gen.
- `std/cells.act` — `defcell` + `prs *` + `sizing` + implementation-relation idioms.
- `std/arb.act` — arbiters, state-conditioned PRS (`prs <_v> { }`), nondeterministic CHP.
- `std/func.act` — parameter & bit-manipulation functions.
- `math/fxp.act` — operator overloading on a pure structure (`fixpoint<A,B>`).
- `std/io/iomux.act`, `std/mem.act` — merge/demux + memory idioms.

Refresh: `git clone --depth 1 https://github.com/asyncvlsi/stdlib && rm -rf stdlib/.git`.
