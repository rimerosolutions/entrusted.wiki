Please refer to the refer to the [README for the component](https://github.com/rimerosolutions/entrusted/tree/main/app#components) that you're trying to build. You'll need to install a recent version of [the Rust toolchain](https://www.rust-lang.org/tools/install) in order to compile the software.

On Linux, the easiest way to ensure that you've got all the required dependencies is to check the [package dependencies used to create release binaries](https://github.com/rimerosolutions/entrusted/blob/main/ci_cd/support/Dockerfile.linux.amd64). The `Dockerfile` refers to Debian, but package names should be similar for other Linux distributions.

For Windows and Mac OS, installing the Rust toolchain and its dependencies should be enough in terms of build requirements.
