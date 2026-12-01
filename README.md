# bidama-okite

okite (掟): the rules one lives by, strictly kept: blue's decision ledger. Every decision is a record (id, date, one-line rule, why) carrying the blue laws that enforce it, generative over seeded values; the build fails when a decision has no law or a law fails. RULES.md, the card a person or a model reads to learn blue, is generated from it

okite (掟): a blue bidama: the rules one lives by, strictly kept

## Use

In a project's Bluefile:

```
source("bidama-okite", "github:pleme-io/bidama-okite", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("okite", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/okite/okite.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/okite` with its history.
