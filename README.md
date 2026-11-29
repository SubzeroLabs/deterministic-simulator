# The Mysten Simulator

**This is a fork of https://github.com/madsim-rs/madsim**

The madsim project is building a tokio-like (but not 100% compatible) deterministic runtime.
This fork modifies the original project to produce a drop-in replacement for tokio.

## Updating the Tokio dependency

The simulator uses [MystenLabs' Tokio fork](https://github.com/MystenLabs/tokio-msim-fork)
for `real_tokio` and `tokio-util`. Use a revision from that repository so consumers
that also use Mysten's simulator can resolve both packages from the same source.

1. Find the commit on the upstream fork's branch for the desired Tokio version.
   For example, the currently pinned version is 1.52.1.

   ```sh
   git ls-remote --exit-code https://github.com/MystenLabs/tokio-msim-fork.git refs/heads/msim-1.52.1
   ```

2. Set the `tokio` package version in [`msim-tokio/Cargo.toml`](msim-tokio/Cargo.toml)
   to the corresponding Tokio version. Set all `rev` values for the Mysten fork
   in [`msim/Cargo.toml`](msim/Cargo.toml) and `msim-tokio/Cargo.toml` to the
   same full commit SHA. This includes both copies of the `real_tokio` dependency
   in `msim/Cargo.toml`, since the workspace builds with and without `cfg(msim)`.
3. From the workspace root, run the two test configurations used by
   [CI](.github/workflows/ci.yml):

   ```sh
   cargo test --release --no-fail-fast
   RUSTFLAGS="--cfg msim" cargo test --release --no-fail-fast --lib --bins
   ```

## Usage:

TODO
