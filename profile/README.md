# The Jihoop Project

We build a self-hosted language, a proof kernel and the tools we use to develop them.
Our native compiler runs on Linux x86-64 and AArch64 and also targets WebAssembly.

[Start here](https://jihoop-lang.github.io/) · [한국어](https://jihoop-lang.github.io/ko/) · [Contribute](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.md) · [Try a program](https://jihoop-lang.github.io/jihoop/#playground)

## From source to shell

| I want to… | Start with |
| --- | --- |
| Build a native executable or check a proof | [jihoop](https://github.com/jihoop-lang/jihoop) |
| Automate a task or process data | [Jihoop Script](https://github.com/jihoop-lang/jihoop-script) |
| Explore machine-checked mathematics | [libmath](https://github.com/jihoop-lang/libmath) |
| Install tools from GitHub releases or source | [jpm](https://github.com/jihoop-lang/jpm) |
| Build, test and package programs for release | [jbuild](https://github.com/jihoop-lang/jbuild) |
| Inspect a pipeline before running it | [jsh](https://github.com/jihoop-lang/jsh) |
| Build a terminal interface | [tui](https://github.com/jihoop-lang/tui) |
| Publish a manual with runnable examples | [Folio](https://github.com/jihoop-lang/folio) |

## Try the tools together

With jihoop, Jihoop Script and jpm on your Linux PATH, install the shell
and a word counter written in [Jihoop Script](https://github.com/jihoop-lang/jihoop-script/blob/main/examples/script/top.jhps).

```sh
jpm sync
jpm install jsh
jpm install jtop
jsh --plan 'echo red blue red | jtop 1'
jsh -c 'echo red blue red | jtop 1'
```

The first invocation shows how jsh resolves each command. The second prints `red 2`.
