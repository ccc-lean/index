# Lean package index (lake-plus)

The package index of [lake-plus](https://github.com/ccc-lean/lean4/tree/lake-plus), a fork of Lake.
It only records which version of which package is at which commit of which repository;
the source stays in each package's own repository. Format:
[index-format.md](https://github.com/ccc-lean/lean4/blob/lake-plus/doc/ccc-claude/index-format.md).

```toml
[[require]]
name = "batteries"
version = "^4.37"
```

or `lake add batteries`. Versions are added with `lake publish --index <checkout of this repo>`
(or `rupm publish`); published versions never change, and are withdrawn with `"yanked": true`.
