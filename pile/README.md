# pile

This journal's own data pile: every piece's text, sealed. **You do not need it to read the journal.**
Each piece's `index.md` is the text, as it always was.

What it is for is proof. Each piece's text was cut into small chunks, and each chunk was sealed under its own
key. The chunks are chained into a manifest and signed. The piece's `core.json`, beside its `index.md`,
publishes the keys. Anyone can then open the chunks and check that they read, in order, exactly as
`index.md` does. If a passage is ever withheld, its chunks stay sealed and the page shows how much is
missing, not what it said.

    pile/<Piece>/text/inbox/manifest.json     the signed chain of every chunk ever sealed for the piece
    pile/<Piece>/text/inbox/<hash>.enc        one sealed chunk, named by its own hash
    pile/<Piece>/text/inbox/<hash>.kage       that chunk's key, wrapped to the owner
    pile/<Piece>/text/revisions/NNNN.json     one version: the chunks in reading order

The format is [data-pile](https://github.com/FCCN-ANTIBODY/data-pile)'s drop channel, so its `bin/verify`
checks any of these directories as it stands. `pile.yml` at the root names the signer, the recipient and the
cutting policy. Nothing here is edited by hand: the tools write it, and an edit would break the chain.
