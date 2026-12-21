# Working across the Jihoop Project

[한국어](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.ko.md) · [Project guide](https://jihoop-lang.github.io/)

For a change to one tool, start with its README. To exercise the tools together,
clone the repositories as siblings on Linux x86-64 or AArch64.

```sh
mkdir jihoop-project
cd jihoop-project
for name in .github jihoop jihoop-script tui jpm jsh folio libmath jihoop-lang.github.io; do
    git clone "https://github.com/jihoop-lang/$name.git"
done
ln -s .github/AGENTS.md AGENTS.md
./.github/dev prepare
./.github/dev test
```

The shared [agent guide](AGENTS.md) lives in the .github checkout. Keep
any existing workspace guide and link to this one from it if needed.
`prepare` builds Jihoop from its seed, bootstraps Script, obtains exact
locked commits from the sibling repositories and builds the applications.
It leaves the user's installed tools alone. `test` uses a temporary jpm prefix
to install the compilers, libraries and applications. It builds a native
Script import, checks a proof and its rejection, runs a pipeline through jsh
and generates a Folio manual.

`./.github/dev verify` prepares the workspace and runs native suites and the
installation test. Add `--cross` for the other hosts with Node and QEMU.
It also runs jpm, jsh, Folio and tui under the other Linux architecture.
Set `QEMU_AARCH64` or `QEMU_X86_64` to the emulator path if it is outside `PATH`.
Add `--sites` for site builds, downloads, installers and browser examples.
The site checks use the older Jihoop release pinned by the manual, so
keep the full Git history. The libmath suites use Python 3. The optional
libmath and project website checks run when those repositories are present.

## Improving the languages from a real example

Start with the smallest working or failing user program. Look for the same
workaround in the compiler, Script and another consumer. Put reusable
operations in the appropriate standard library and keep application policy in
the application. Change language rules when a library cannot express the
intended semantics cleanly. Test the positive and negative cases, migrate
the caller and remove its superseded code. Explain any remaining constraint
with a reproducible example and its source location.

For a committed local change to Jihoop, use the existing selector in the
consumer's manifest. The following commands assume the change is on the
declared branch. Local fetches only read commits. They preserve the public
URL and do not consult the remote.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
(cd jihoop-script/compiler && "$JIHOOP" update jihoop --local ../../jihoop)
(cd jpm && "$JIHOOP" update jihoop --local ../jihoop)
./.github/dev verify
```

Use `fetch --local NAME DIR` to reproduce an existing lock. Use `jihoop path NAME`
to locate a direct dependency from a build script. This query works offline
and leaves the lock unchanged. Use `update` only
for the pins affected by the change. Before sharing a new lock or CI ref,
make the referenced commit available in its source repository.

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
