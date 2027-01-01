# Homebrew tap

Files staged here belong in the [`olegpustovit/homebrew-tap`](https://github.com/olegpustovit/homebrew-tap) repo.
After a release, copy `Formula/rssdude.rb` into that repo with the real SHA256s filled in.

## End-user install

```bash
brew tap olegpustovit/tap
brew install rssdude
```

## Release workflow

From a clean checkout of the approved `dev` commit with a new Cargo version,
use stable Rust and the macOS SDK on Apple Silicon. Never tag an old
commit containing `release.yml`: it can still trigger the old publisher.
Build and verify locally from the repo root (no upload):

```sh
set -eu
target=aarch64-apple-darwin
cargo test --locked
cargo build --locked --release --target "$target"
bin="target/$target/release/rssdude"
codesign --verify --strict "$bin"
version=$("$bin" --version)
tag="v${version#rssdude }"
archive="dist/rssdude-$tag-$target.tar.gz"
mkdir -p dist
tar czf "$archive" -C "target/$target/release" rssdude
shasum -a 256 "$archive" > "$archive.sha256"
shasum -a 256 -c "$archive.sha256"
```

The binary uses the linker's ad hoc signature, not Developer ID or notarization.
Only with explicit publishing approval, in the same shell and at the same commit:

```sh
git tag -a "$tag" -m "$tag"
git push origin "refs/tags/$tag"
gh release create "$tag" --verify-tag --generate-notes "$archive" "$archive.sha256"
```

Verify both assets on the published release. Update the tap formula separately
with the new version and the tarball's SHA256 from the sidecar.
