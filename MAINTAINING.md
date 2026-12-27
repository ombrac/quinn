# Maintaining the fork

This fork of [quinn](https://github.com/quinn-rs/quinn) holds the crate `ombrac-quic`, the QUIC stack
of [ombrac](https://github.com/ombrac/ombrac). It keeps the history of upstream, so that fixes can be
merged with git.

- `ombrac` is the branch to work on. It follows `0.11.x` of upstream.
- `main` is that of upstream, without any changes.

## Layout

quinn and quinn-proto are one crate here, in the folder `quinn`. quinn-proto is its module `proto`:

| Upstream          | Here              |
|-------------------|-------------------|
| `quinn/src`       | `quinn/src`       |
| `quinn-proto/src` | `quinn/src/proto` |

The other folders are left alone and not built. quinn-udp comes from crates.io, as a published crate
can't depend on the copy in this repository.

To keep merges simple, change as little as possible that does not need to change. Leave the
formatting, the edition and the features of upstream as they are.

## Merging upstream

```bash
git remote add upstream https://github.com/quinn-rs/quinn
git fetch upstream 0.11.x
git merge upstream/0.11.x
```

Git follows the moved files. What it can't merge is mostly one of these:

- **Imports in `quinn/src/proto`**, where `crate` became `crate::proto`. Take the side of upstream. Then
  run this, which is also needed for lines that git could merge:

  ```bash
  grep -rl 'crate::' quinn/src/proto |
    xargs perl -pi -e 's/(?<![\$\w])crate::(?!proto\b)/crate::proto::/g'
  ```

- **Files that are left in `quinn-proto`**, because ours have too little in common with them:
  `congestion/bbr` and `connection/assembler.rs` were rewritten. Check whether the problem that
  upstream fixed exists in ours as well, then `git rm` them. Changes to `quinn-proto/Cargo.toml` belong
  into `quinn/Cargo.toml`.
- **`.github/workflows`**, which are not used here: `git rm` them.
- **`Cargo.lock`**: take ours with `git checkout --ours Cargo.lock`, then run `cargo update --workspace`.

Then run the tests, and compare the throughput before and after with
[`benches/tunnel/run.py`](https://github.com/ombrac/ombrac/tree/main/benches) of ombrac.

Pull requests with a merge from upstream need a **merge commit**. After squashing or rebasing, git
would not know what was merged, and the next merge would bring all conflicts back.

## Releasing

ombrac depends on a commit of this repository and on a version of the crate. cargo uses the commit to
build ombrac, and the version once ombrac is published. So whenever something has changed here:

1. Raise the version in `quinn/Cargo.toml`, and merge that.
2. Run `cargo publish -p ombrac-quic`.
3. In ombrac, set `rev` and `version` of `ombrac-quic` in `Cargo.toml` to the same state.

ombrac can only be published after this.
