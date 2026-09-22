# A repository of packages for OCaml with modular macros

A repository of [OPAM][opam] packages for [Modular Macros][modular-macros]
(MacoCaml).

![GitHub Actions status](https://github.com/modular-macros/modular-macros-opam/workflows/Build/badge.svg)

### Setting up

Installing the MacoCaml prototype compiler:
```
opam switch create macocaml \
  --packages=ocaml-variants.5.5.0+macocaml-prototype-2026-09-22 \
  --repos=default,macocaml=git+https://github.com/modular-macros/modular-macros-opam.git
```

The compiler is built from the
[macocaml-prototype-2026-09-22](https://github.com/modular-macros/ocaml-macros/tree/macocaml-prototype-2026-09-22)
branch of the
[modular-macros/ocaml-macros](https://github.com/modular-macros/ocaml-macros)
repository.

On such a switch the ported packages install by their usual names —
`opam install dune ppxlib letrec ...` resolves to the
`+macocaml-2026-09-22` builds (a marker package installed with the
compiler keeps stock builds of overridden packages out).  cmdliner,
cppo, logs and uutf need no port on this prototype: their stock
releases build unmodified.

The previous prototype,
[macocaml-prototype-2026-08-06](https://github.com/modular-macros/ocaml-macros/tree/macocaml-prototype-2026-08-06),
and its `+macocaml` builds remain available
(`--packages=ocaml-variants.5.5.0+macocaml-prototype-2026-08-06`).

### Formatting MacoCaml code

`ocamlformat.0.29.0+macocaml-2026-09-22` formats MacoCaml syntax
(quotations, splices, `$let`/`$gen`/`$val`, template functors).  It is
a stock-OCaml tool: install it on a stock switch that has this
repository added, e.g.
```
opam switch create 5.5.0
opam repo add macocaml git+https://github.com/modular-macros/modular-macros-opam.git
opam install ocamlformat.0.29.0+macocaml-2026-09-22
```
It cannot be installed on a MacoCaml switch (its sources use the
reserved `>>` operator); point `dune fmt` or your editor at the
stock-switch binary.

[modular-macros]: https://www.cl.cam.ac.uk/~jdy22/projects/modular-macros/
[opam]: https://opam.ocaml.org/
