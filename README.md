# Scoop bucket for Rusty Explorer

[Rusty Explorer](https://github.com/Vatthanachai/rusty-explorer) is a fast file manager for Windows, written in Rust.

```
scoop bucket add rusty-explorer https://github.com/Vatthanachai/scoop-rusty-explorer
scoop install rusty-explorer/rusty-explorer
```

`scoop update rusty-explorer` brings new versions: this bucket follows the GitHub releases by itself (the portable zip of
each release, x64 and ARM64).

The first release with a portable zip is the one after 1.2.0; until it is out, `scoop install` cannot download 1.2.0.

Settings live in the `data` folder of the install, which Scoop keeps through updates.

The old `rustyfiles` manifest is in `deprecated/`: it installed gelenmedya/rustyfiles and is no longer updated.

Problems with Rusty Explorer itself go to its [issues](https://github.com/Vatthanachai/rusty-explorer/issues).
