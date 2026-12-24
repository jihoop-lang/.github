# Working across the Jihoop Project

[한국어](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.ko.md) · [Project guide](https://jihoop-lang.github.io/)

For a change to one tool, start with its README. To exercise the tools together,
clone the repositories as siblings on Linux x86-64 or AArch64.

```sh
mkdir jihoop-project
cd jihoop-project
for name in .github jbuild jihoop jihoop-script tui compress image gui jway jterm jem jpm jsh folio libmath jihoop-lang.github.io; do
    git clone "https://github.com/jihoop-lang/$name.git"
done
ln -s .github/AGENTS.md AGENTS.md
./jbuild/bootstrap
export PATH="$PWD/jbuild/out:$PATH"
jbuild build
jbuild test installed
```

The shared [agent guide](AGENTS.md) lives in the .github checkout. Keep
your existing workspace guide if you have one. The first command builds
jbuild from the bundled Jihoop seed without Script. `jbuild build` then
builds both languages and the applications, using local Git histories to
reproduce their locks. Include the compress checkout for jpm 0.2.0 even
when skipping the image and GUI projects. `jbuild test installed` uses a
temporary prefix to exercise the installed compilers, libraries, jbuild,
jpm, jsh and Folio together.

## Find and run tests

From the workspace root, [the plan](build.jbuild) names each checkout.
These commands work in any order after the initial build.

```sh
jbuild test --groups
jbuild test --list
jbuild test --list --filter Unicode
jbuild test --show jsh:terminal/editing
jbuild test jsh:terminal/editing
jbuild test jsh:terminal tui:unit
jbuild test jsh
jbuild -C jsh test terminal/editing
jbuild test
```

The first four commands only read the catalog. `--list` gives each case
a source location. `--show` also prints the shared setup, inputs and
expectations. You can combine selectors, and each matching case runs once.
For a single checkout, omit the member prefix. For tooling use
`jbuild test --json`.

Put the entry point and dependencies in `jihoop.jihoop`. Use `build.jbuild`
for named groups. Split large groups by topic into explicitly included
`.jtest` files. Describe the behavior and check a result in each case.
A project created with `jihoop init` can start with this `build.jbuild`.

```text
group greeting "Command-line greetings" {
    test hello "Print the default greeting on one line" {
        run stdout "Hello, jihoop!\n" stderr ""
    }
}
```

Use `jbuild test greeting/hello` to check just that case. See the
[jbuild guide](https://github.com/jihoop-lang/jbuild) for table rows,
native checks, Script blocks and shared setup.

## Development, installation and releases

Use `jbuild build` or `jbuild run` for development. Keep the runtime
dependencies in the program's manifest. Put test tools in a separate
manifest such as `testing/jihoop.jihoop`. If a program needs data files,
declare them in `release.jbuild`. For example, jterm uses
`tree "@gui/assets" "assets"` to include the fonts from its locked gui revision.

`jpm install NAME` checks for a GitHub release matching the selected commit,
CPU and operating system. When that build is absent, jpm uses `jbuild stage`
to prepare one host installation. Select `--binary` or `--source` to require
a method.
On a matching version tag, GitHub Actions runs `jbuild release` for Linux
x86-64 and AArch64. For each additional supported host, add
`target "aarch64-macos"` or `target "x86_64-windows"` to `release.jbuild`.
Use jbuild 0.2.0 or later. The release job skips the development plan
and test tools. See the [jbuild action](https://github.com/jihoop-lang/jbuild/blob/main/action.yml).

## Verification

For everyday work, run the cases that exercise the change and any affected
consumer. For example, use `jbuild test jihoop:programs/hello` or
`jbuild test libmath:programs/winding`. Main branch pushes and pull requests
run each repository’s regular tests on GitHub Actions. The workspace
repository checks installation. You can continue working after a push.

For a Jihoop release, push the matching version tag after preparing the
release commit. [Release CI](https://github.com/jihoop-lang/jihoop/blob/main/.github/workflows/release.yml)
checks the compiler, reproduces the seeds and publishes the verified
downloads. The commands below are available for manual investigation.

`jbuild test` runs the regular groups, including installation checks.
Use Git with full history, a working PTY, curl, Node.js and the usual
Linux utilities. Some checks open local sockets. The jway, compress, image,
gui, jterm, jem, libmath and homepage suites join the catalog when their
checkouts are present.
Run `jbuild -C jterm build` to build [jterm](https://github.com/jihoop-lang/jterm)
and `jbuild test jterm:grid/reflow` to check wrapping. A standalone build
fetches the compress, image, gui and tui releases in jterm's lock. The
workspace build can use their local Git histories. With these checkouts
beside jterm, run
`jbuild -C jpm test workspace/jterm` to check the fonts and an offline
rebuild without jway. jpm's Pages workflow repeats the check with the
installer's private tools. Keyboard input uses libxkbcommon.

With [Jem](https://github.com/jihoop-lang/jem) beside jterm and its dependencies,
`jbuild build` fetches the editor's locked commits from those checkouts.
Run `jbuild -C jem build` to build the editor and `jbuild test jem:buffers/state`
to check that each buffer keeps its own cursor and undo history.
Use `jbuild test image:codecs/memory gui:images/player jterm:images/inline jem:buffers/images`
to check image decoding, playback and the two applications.

For private display tests, place [jway](https://github.com/jihoop-lang/jway)
beside gui and jterm. Use the workspace Jihoop and Jihoop Script builds.
jway is a small Linux
Wayland server and includes a headless compositor. Its default build only
uses Jihoop. The GUI and terminal cases build the server on demand, create
a private socket and send input through an inherited control channel.
The applications still use Vulkan. Run these examples without a desktop.

```sh
jbuild -C jway build
jbuild test jway:protocol/pixels jway:control/stream
jbuild test gui:headless/shm jterm:headless/mouse jterm:wayland/composition
```

```sh
jbuild test jihoop:bootstrap libmath:script
jbuild test :cross
jbuild test :site
jbuild test --all
```

The first three commands select the seed and compiler checks, independent
proof models, QEMU and WASI targets, and site builds with installers and
browser workers. `:cross` also runs the apps on the other Linux architecture.
Set `QEMU_AARCH64` or `QEMU_X86_64` if your emulator is outside `PATH`.
The site checks use the historical release pinned by the manual.

`--all` includes **every** optional group. Run `jbuild test --groups` to
see the requirements. For a complete workspace these include Agda, C and
Vulkan headers, a Vulkan driver, SPIRV-Tools and a live Wayland display.
Some jterm interaction cases use Bash, Vim or tmux. The optional KWin
cases use a virtual Wayland output, a private D-Bus session and Qt 6 qdbus.
Input tests require Fcitx 5 or the IBus Wayland panel with the matching
Hangul engine. Window checks use Spectacle and ImageMagick.
DMA-BUF import checks use EGL and GLES 2 on a hardware GPU.
For `:browser`, put `playwright-core`
and `axe-core` on `NODE_PATH` and set `CHROME` to Chromium. The local Folio
binary starts a loopback preview for each browser check.

## Improving dependencies through real use

An application can reveal a problem in any library, framework, tool or
language it uses. A single reproducible case is enough to investigate.
Check the public API and the version in use. If the API already solves the
problem, use it and improve the example that would have helped you find it.

For example, if Backspace in jpm breaks a character into pieces, test the
character boundary in tui. Fix the shared editing primitive there and check
the search field in jpm. Keep package filtering in jpm. Apply the same
reasoning to future projects. A GUI app that implements Tab navigation
in every dialog could contribute focus traversal to its framework. A manual
that repairs generated links could reveal a bug in Folio.

Follow the problem through the dependency chain. Change language rules when
a library cannot express the intended semantics cleanly. Test normal and
failing cases, migrate the caller and remove its workaround. For any remaining
constraint, give a minimal example, its impact and where to fix it.

### Trying a local dependency change

Use the selector in the consumer's manifest. For a tag or revision, first
set it to the new tag or commit in `jihoop.jihoop`. For a branch, commit
your work on that branch. Local fetches preserve the public URL and do
not consult the remote.

For a tui change used by the jpm browser, run these commands from the
workspace root after `jbuild build`.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
jbuild -C tui test unit/unicode
(cd jpm && "$JIHOOP" update tui --local ../tui)
jbuild -C jpm test terminal
```

For a Jihoop change used by both Script and jpm, update those two consumers.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
(cd jihoop-script/compiler && "$JIHOOP" update jihoop --local ../../jihoop)
(cd jpm && "$JIHOOP" update jihoop --local ../jihoop)
jbuild test jihoop-script:language/argv jpm:cli
```

Use `fetch --local NAME DIR` to reproduce an existing lock. Use `jihoop path NAME`
to locate a direct dependency from a build script. This query works offline
and leaves the lock unchanged. Use `update` only
for the pins affected by the change. Before sharing a new lock or CI ref,
make the referenced commit available in its source repository.

## Choosing where code belongs

- Use jihoop for native programs, the proof kernel and Linux interfaces.
  Preserve the compiler's independent bootstrap path.
- Define builds and tests in jbuild. Use Jihoop Script for shared helpers,
  stateful checks and benchmarks. The shared [tui PTY driver](https://github.com/jihoop-lang/tui/tree/main/testing)
  exercises interactive tools under a real terminal.
- Use jsh for interactive examples and pipelines. Keep examples usable
  with a fresh configuration and spell out the programs they require.
- Give a public Jihoop project a root `jihoop.jihoop`. Use Git dependencies
  and commit `jihoop.lock` for libraries outside the repository. Users can
  then install it with `jpm install NAME`, and `jpm sync` can discover it.
  Add English and Korean descriptions, aliases or custom entry points
  to the [jpm registry](https://github.com/jihoop-lang/jpm/blob/main/registry.jpm).
- Write manuals with Folio. Preview generated files with `folio serve DIR`.
  Check translated examples and navigation together.

Run the relevant cases before proposing a change. When porting
a test, compare the old and new failure cases as well as successful output.
Document any external tools needed to reproduce the checks.
