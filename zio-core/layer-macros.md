# Layer macros

## Work in the number of layers, not in the number of paths (2026-12-30, https://github.com/zio/zio/pull/11189)

Two layers can depend on the same third one, so the number of paths through the graph grows exponentially. Anything
that visits every path does too: the generated tree, `LayerTree.fold`, and the types.

- `LayerTree.Defs` binds each shared sub-graph to one `val`, and `Ref` uses it.
- On Scala 3, `typeOfTree` computes the types itself. `and` must leave out the types that are already in the
  intersection. Without it, the input type grows with the number of paths as soon as the first layer needs the
  remainder: compiling the core tests plus a chain of 34 layers took 134 s instead of 45 s. With 28 layers, the
  difference is hard to see, so time a longer chain.
- `++` needs a `Tag` and prunes, so it is only for the layers written by the user. Shared sub-graphs use `+!+`.
