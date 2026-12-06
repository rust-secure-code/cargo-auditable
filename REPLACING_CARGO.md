# Using `cargo auditable` as a drop-in replacement for `cargo`

**Note:** This document describes Unix-like systems, but similar approaches can be applied to Windows as well. Pull requests adding recipes for Windows are welcome.

To use `cargo auditable` in place of `cargo` only when you call it yourself from the sell, use a shell alias:
```bash
alias cargo="cargo auditable"
```
When entered into the shell, it will only persist for the duration of the session. To make the change permanent, add it to your shell's configuration file (`.bashrc` for bash, `.zshrc` for zsh, `.config/fish/config.fish` for fish).

## When called through other commands

When calling other programs such as `cmake` or `maturin`, the shell alias usually isn't honored. In this case you can use a different approach:

1. Run `which cargo` to locate the Cargo binary
2. Copy the snippet provided below and replace '/path/to/cargo' with the path you got at step 1
3. Save it to a file named `cargo`
4. Run `chmod +x cargo` to make the script executable
5. Prepend the path to the directory where you saved the script to your `PATH` environment variable. For example, if you saved the script as `$HOME/.local/bin/cargo`, you need to make sure `$HOME/.local/bin/` is on your `PATH`. The exact way to do this varies depending on the shell; in bash it's `export PATH="$HOME/.local/bin/:$PATH"`

```bash
#!/bin/sh
REAL_CARGO='/path/to/real/cargo' # replace this with your path
exec "$REAL_CARGO" auditable "$@"
```

If you want to preserve rustup's `+toolchain` syntax, shift it before the `auditable` subcommand:

```bash
case "$1" in
  +*) toolchain="$1"; shift; exec "$REAL_CARGO" "$toolchain" auditable "$@" ;;
   *)                        exec "$REAL_CARGO"              auditable "$@" ;;
esac
```

### Nested Cargo invocations

This wrapper only intercepts calls that look up `cargo` on `PATH`. Build
scripts and Cargo subcommands may instead call the executable named by
[`CARGO`](https://doc.rust-lang.org/cargo/reference/environment-variables.html).
If that variable points to the real Cargo binary, those calls bypass the
wrapper and do not get `auditable` automatically. If you control such a
caller and want its nested build to include auditable metadata, invoke
`"$CARGO" auditable build` explicitly.
