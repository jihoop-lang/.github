# Working across the Jihoop Project

[한국어](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.ko.md) · [Project guide](https://jihoop-lang.github.io/)

For a change to one tool, start with its README. To exercise the tools together,
clone the repositories as siblings on Linux x86-64 or AArch64.

```sh
mkdir jihoop-project
cd jihoop-project
for name in .github jihoop jihoop-script jpm jsh folio; do
    git clone "https://github.com/jihoop-lang/$name.git"
done
./jihoop/dev
JIHOOP="$PWD/jihoop/out/jihoop" ./jihoop-script/dev
./jpm/dev
./.github/dev test
```

The first build fetches pinned dependencies. The integration test uses
temporary installations of jsh, Folio and a Script word counter. It verifies
a command preview, runs the pipeline and builds a manual through jsh.

## Choosing where code belongs

- Use jihoop for native programs, the proof kernel and Linux interfaces.
  Preserve the compiler's independent bootstrap path.
- Use Jihoop Script for build automation, test cases and benchmarks.
  Keep shell entry points short. The shared [tui PTY driver](https://github.com/jihoop-lang/tui/tree/main/testing)
  exercises interactive tools under a real terminal.
- Use jsh for interactive examples and pipelines. Keep examples usable
  with a fresh configuration and spell out the programs they require.
- Publish command metadata in the [jpm registry](https://github.com/jihoop-lang/jpm/blob/main/registry.jpm).
  Include both English and Korean descriptions.
- Write manuals with Folio. Preview generated files with `folio serve DIR`.
  Check translated examples and navigation together.

Run the affected repository's tests before proposing a change. When porting
a test, compare the old and new failure cases as well as successful output.
Document any external tools needed to reproduce the checks.
