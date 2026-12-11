# ACT reference material (offline mirror)

Supporting material for [`../ACT_GUIDE.md`](../ACT_GUIDE.md). Start there — this folder
is the raw source it was distilled from, kept locally so future sessions don't need network.

## `wiki/`
Raw DokuWiki markup fetched from
`https://avlsi.csl.yale.edu/act/doku.php?do=export_raw&id=<page>`; all pages were
re-fetched on 2026-12-11. Filenames encode the page id with `:` → `__`, e.g.
`language__langs__chp.txt` = `language:langs:chp`.

Language pages included: start, introduction, types, types2 (+proc/data/chan), impl,
interface, connections, expressions, controlflow, debugging, namespaces, attributes,
syntacticreplication, and langs: start/chp/hse/prs/dflow/refine/sizing/spec.

Tool/config pages included: tools:start, tools:actsim, tools:prsim, tools:prs2sim,
tools:netgen (= prs2net), tools:chp2prs, stdoptions:start, config:start, config:netlist.

To refresh or add a page (Node ≥18):
```sh
node -e 'const id=process.argv[1];fetch(`https://avlsi.csl.yale.edu/act/doku.php?do=export_raw&id=${id}`,{headers:{"User-Agent":"Mozilla/5.0"}}).then(r=>r.text()).then(t=>process.stdout.write(t))' "language:langs:prs" > wiki/language__langs__prs.txt
```
(If the output begins with `<!DOCTYPE` / contains `<html`, the page id was wrong / doesn't
exist — note that the dataflow page's slug is `dflow`, not `dataflow`, and the prs2net page
is `netgen`, not `prs2net`.)

## `stdlib/`
Clone of https://github.com/asyncvlsi/stdlib at commit `b35bc2e` (2026-11-26), with
`.git`/`.gitignore` removed. The 2026-11 refresh removed most explicit `leak_adjust`
sizing (leakage adjustment is now on by default), moved `xor2` into `std::cells` as
`XOR2X1`, made `LATCHLO`/`LATCHHI` cells, and added `fixpoint::eq`. The most instructive
files:
- `std/channel.act` — canonical `defchan` with the full method set (send/recv/init/probe).
- `std/data.act` — `deftype` with `set`/`get` (`d1of`, `d1of2`, `dualrail`, `Mx1of2`).
- `std/gates/treegates.act`, `std/gates/decoder.act` — algorithmic/recursive hardware gen.
- `std/cells.act` — `defcell` + `prs` + `sizing` + implementation-relation idioms
  (the file now relies on default leakage adjustment rather than `prs *`).
- `std/arb.act` — arbiters, state-conditioned PRS (`prs <_v> { }`), nondeterministic CHP.
- `std/func.act` — parameter & bit-manipulation functions.
- `math/fxp.act` — operator overloading on a pure structure (`fixpoint<A,B>`).
- `std/io/iomux.act`, `std/mem.act` — merge/demux + memory idioms.

Refresh: `git clone --depth 1 https://github.com/asyncvlsi/stdlib` then copy it over
`stdlib/` and remove `.git`/`.gitignore`. The installed copy under
`$ACT_HOME/act` additionally contains ACT-flow `sim/` and `syn/` directories that are not
in the upstream stdlib repo.
