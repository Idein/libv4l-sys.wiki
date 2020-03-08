
## リリース手順

1. Read [official document](https://doc.rust-lang.org/cargo/reference/publishing.html)
1. Put your API token to `~/.cargo/credentials`
1. Check owners of crate
    ```
    $ cargo owner --list
        Updating crates.io index
    eldesh (eldesh)
    github:idein:engineers (Engineers)
    ```
1. Make a release branch
    ```
    $ git checkout -b release/x.y.z
    ```
1. Bump up version
    1. Update `Cargo.toml > version`
    1. `cargo build` (updating `Cargo.lock`)
1. Check test passing
    ```
    $ cargo build --examples
    $ cargo doc
    $ cargo test
    ```
1. Check packaging passing
    ```
    $ cargo package
    ```
1. Push the branch
    ```
    $ git push release/x.y.z
    ```
1. Make a pull request
1. Merge the pull request
1. Add a new tag
    ```
    $ git tag vX.Y.Z
    ```
1. Clone to the new working directory
    ```
    $ git clone file:///home/idein/libv4l-sys new-libv4l-sys
    $ cd new-libv4l-sys
    $ git checkout vX.Y.Z
    ```
1. Packaging (at new working dir)
    ```
    new-libv4l-sys$ cargo package
    ```
1. Calm down
    ```
    new-libv4l-sys$ cargo publish --dry-run
    ```
1. Publish (at new working dir)
    ```
    new-libv4l-sys$ cargo publish
    ```
1. Publish the new tag
    ```
    new-libv4l-sys$ git push origin vX.Y.Z
    ```
1. :tada:

