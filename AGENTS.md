# AGENTS.md — distro-arch

The **Arch Linux image family** — charly's `box/arch`. It OWNS the Arch
base/builder stack locally (`arch`, `arch-builder`, `cuda-arch-builder`) and the
Arch-rooted images and VMs, discovered from `box/` and `candy/`. Every shared
candy layer is an `@github.com/opencharly/<layer-*|pod-*|plugin-*>:<tag>` ref
into its standalone candy repo; there is **no namespace import** (`import: []`).

Canonical files:

- `charly.yml` — the root manifest: the `discover:` tree, the inline VM and
  check-bed entities, and the two `skill:` routing nodes this repo's own test
  candies own (`arch-pac-test`, `arch-aur-test`), each carrying
  `name`/`family`/`owner` and no body — and no `triggers` either (measured; the
  corpus's generated `DISPATCHER.md` carries no row for them, consistently).
- `candy/arch-skills/charly.yml` — the `arch-skills` bundle candy PLUS the four
  `skill:` routing nodes whose only other owner was an image (`arch`,
  `arch-builder`, `arch-test`, `charly-arch`), each with
  `owner: arch-skills`. A skill's `owner:` must be a CANDY: an image is a
  `candy:` node carrying `base:`/`from:`, so it has no source directory, its
  skill's prose can never be read and the node never reaches the
  `ai.opencharly.skill` label (opencharly/sdk#434). The candy is composed into
  every image that carries one of those skills.
- `.agents/skills/<name>/SKILL.md` — the seven skill BODIES, one directory per
  node's `name:`, at THIS REPO'S ROOT. The reader — in `deploykit` and in the
  marketplace corpus alike — resolves `<repo root>/.agents/skills/<name>/`, so
  the tree is the one canonical base and there is no copy beside the owning
  candy (opencharly/opencharly#557; it supersedes the candy-dir base that
  opencharly/sdk#434's re-home used). The files are the source of record for
  the prose.
- `box/<name>/charly.yml` — one manifest per image / builder / test box.
- `candy/<name>/charly.yml` — the arch-local test candies and the skill bundle.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-distros:arch` — the Arch base image; root of the pac hierarchy.
- `/charly-distros:arch-builder` — the pixi/npm/cargo/yay builder.
- `/charly-distros:arch-test`, `/charly-distros:arch-pac-test`,
  `/charly-distros:arch-aur-test` — the test boxes and their pac/aur candies.
- `/charly-coder:charly-arch` — the charly toolchain image.
- `/charly-vm:arch-cloud-vm` — the cloud-image VM.
- `/charly-image:image` + `/charly-image:layer` — composition and candy
  authoring (`charly.yml` schema, `plan:` step verbs, service declarations).
- `/charly-check:check` — the disposable check beds and `plan:` authoring.

## Build / validate / test

- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no
  per-repo candy gate** and ships only `.github/workflows/tag-on-merge.yml`.
- The functional evidence is the disposable check beds under `charly.yml`
  (`check-arch-vscode-pod`, `check-arch-vm`, `check-arch-pacstrap-vm`, …) and
  the `plan:` `check:` steps on every box and candy. A docs-only change runs no
  runtime bed — the documentation-only change class runs the non-runtime
  standards only.

## Modify this repo

- Edit a skill's body under `.agents/skills/<name>/` at the REPO ROOT and its
  routing node in the owning candy's `charly.yml` together — never the generated
  `SKILL.md` in the marketplace corpus; a corpus regeneration
  (`charly marketplace generate`) projects both. Moving a body back beside a
  candy re-creates the two-base defect: `charly box validate` and the corpus
  would then read different trees.
- Package and behaviour changes go in the matching `distro:` arm and the box's
  `candy:` list; the `@github` refs pin to explicit CalVer tags.
- New behaviour claims belong in a `plan:` as an observable `check:` step, and
  in the owning skill.


## The core check box

`check-arch-core` is this repository's one core check box. Every distro repository has
exactly one, under the same name pattern (`check-arch-core`, `check-cachyos-core`,
`check-debian-core`, `check-fedora-core`, `check-ubuntu-core`), and all five run the same
checks: none of them writes a check of its own — each composes the shared `distro-core` candy
(opencharly/layer-charly-check, `candy/distro-core`), and the checks are that candy's.

Run it with:

    charly check run check-arch-core

It is the required C11 gate for every runtime change to this repository — a box, a candy, a VM,
a builder, a package or a `default:` value. A change that touches only prose runs the
documentation-only change class instead (`/charly-check:check`, "the R10 gate by change class").

The box's VM is built from Arch's own cloud image, so a run first proves that the image boots.
On that fresh disposable VM it then proves:

1. charly is installed from the `charly-arch` package repository the composition declares, and `/usr/bin/charly` runs;
2. the installed charly is the build under test (`charly version` equals the build's own);
3. the charly package repository stays configured (the build replaced only the package);
4. the welded command plugins work with no project (`charly doctor` prints its summary);
5. a package from Arch's own repository installs and runs;
6. the deployment answers on its derived publication, never on a fixed port;
7. after the fresh `charly update` rebuild, checks 1-6 pass again.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
