# simplnx vcpkg registry #

This is the vcpkg registry for [simplnx](https://github.com/BlueQuartzSoftware/simplnx).

[https://devblogs.microsoft.com/cppblog/registries-bring-your-own-libraries-to-vcpkg/](https://devblogs.microsoft.com/cppblog/registries-bring-your-own-libraries-to-vcpkg/)

simplnx is the source of truth for vcpkg. DREAM3DNX and SimplnxOoc get their packages through simplnx's
`vcpkg-configuration.json` and `vcpkg.json`, so a library update touches this registry and simplnx only.

## So you wanna update the version of a Library ##

The steps below use EbsdLib as the example, going to version `X.Y.Z` (for example `3.1.5`). Other ports follow the
same steps, without the EbsdLib-specific parts.

In order:

1. Release the library (EbsdLib repository).
2. Update this registry through a pull request.
3. Point simplnx at the merged registry commit through a pull request.

## 1. Release EbsdLib ##

### Bump the version and merge to `develop` ###

+ Set the version in `EbsdLib/CMakeLists.txt`: `project(EbsdLibProj VERSION X.Y.Z)`.
+ Open a PR into `develop` titled `REL: EbsdLib vX.Y.Z Official Release`. Put the list of changes since the last
  release in the PR description (`git log --oneline vA.B.C..upstream/develop` gives the list).
+ **Squash merge** the PR into `develop`. The squash commit is the release commit (for v3.1.4 it was `d0f4769`,
  "REL: EbsdLib v3.1.4 Official Release (#86)").

### Create the release branch and the GitHub release ###

+ Create the branch `release/vX.Y.Z` on the release commit:

      git fetch upstream
      git push upstream upstream/develop:refs/heads/release/vX.Y.Z

  Check that the branch points at the release commit: `git rev-parse upstream/release/vX.Y.Z`.
+ Go to [https://www.github.com/bluequartzsoftware/EbsdLib](https://www.github.com/bluequartzsoftware/EbsdLib) and
  create a release:
  + Tag `vX.Y.Z` (use the `vX.Y.Z` versioning scheme), target the `release/vX.Y.Z` branch.
  + Put the release notes into the description.
  + Publish the release.
+ Check that the tag points at the release commit. You need this hash for the portfile:

      git fetch upstream --tags
      git rev-parse vX.Y.Z^{commit}

### Compute the SHA512 hash of the source archive ###

vcpkg downloads the archive GitHub creates for the tag. Hash that exact file:

    curl -sL https://github.com/BlueQuartzSoftware/EbsdLib/archive/refs/tags/vX.Y.Z.tar.gz | shasum -a 512

The output should be something like:

    d31090079a27a1c679e77a4a2dfbdf9a7d45e9dec19b0ef1b2af94db5ac449cc3c71884fc07f2af817517154010b6e6390d1d6deb31d678a31fc267d904eeab8  -

Moving or re-creating the tag after this point changes the archive and its hash. Don't.

## 2. Update simplnx-registry ##

Start a branch from the current `master`:

    git clone ssh://git@github.com/bluequartzsoftware/simplnx-registry    # first time only
    git fetch upstream
    git switch -c ebsdlib-X.Y.Z upstream/master

Four files change for a new library version:

| File | What changes |
|---|---|
| `ports/ebsdlib/portfile.cmake` | `SHA512` and `EBSDLIB_COMMIT_HASH` |
| `ports/ebsdlib/vcpkg.json` | `version`, `port-version` reset to 0, and any new `dependencies` |
| `versions/e-/ebsdlib.json` | a new entry with the `git-tree` hash of `ports/ebsdlib` |
| `versions/baseline.json` | the `ebsdlib` `baseline` |

### Update `ports/ebsdlib/portfile.cmake` ###

In `vcpkg_from_github()`, replace the `SHA512` value with the hash from step 1. `REF` is `"v${VERSION}"`, so it
follows `vcpkg.json` and needs no change.

    SHA512 d31090079a27a1c679e77a4a2dfbdf9a7d45e9dec19b0ef1b2af94db5ac449cc3c71884fc07f2af817517154010b6e6390d1d6deb31d678a31fc267d904eeab8

Also replace `EBSDLIB_COMMIT_HASH` with the full hash of the commit the tag points to (`git rev-parse vX.Y.Z^{commit}`
in the EbsdLib repository):

    set(EBSDLIB_COMMIT_HASH "d0f4769ef36d1b1bce9cc5d77e864bb6b3892d08")

The port passes it to the EbsdLib build as `GVS_GIT_HASH`, which EbsdLib reports as its build hash. Nothing checks
it, so a stale value goes unnoticed.

### Update `ports/ebsdlib/vcpkg.json` ###

Set `version` to the library version. **Leave out the 'v'**.

    "version": "3.1.5",
    "port-version": 0,

When the library version changes, reset `port-version` to 0.

When only the port changes (a `portfile.cmake` fix, a new dependency) and the library version stays the same,
increment `port-version` by 1 instead. Each `version` + `port-version` pair gets its own entry in
`versions/e-/ebsdlib.json`, for example:

    {
      "versions": [
        {
          "version": "1.0.8",
          "port-version": 0,
          "git-tree": "0a1311ed57d46398b30528a99c77abbd6a3c274d"
        },
        {
          "version": "1.0.8",
          "port-version": 1,
          "git-tree": "7759d808b49b29f1908b56265ff41e2290607859"
        },
        {
          "version": "1.0.14",
          "port-version": 0,
          "git-tree": "879be173508008c247ec9117a612ce370260b680"
        }
      ]
    }

That says there are 2 vcpkg versions of EbsdLib 1.0.8 and 1 vcpkg version of EbsdLib 1.0.14.

**Check the dependencies.** Every package that the library's CMake looks for (`find_package`) or whose headers it
includes must be in the port's `dependencies`. List what the release looks for:

    git -C EbsdLib grep -n 'find_package(' vX.Y.Z -- CMakeLists.txt cmake Source

A missing dependency doesn't show up in a simplnx build, because simplnx's own manifest installs the same packages.
It shows up only when the port is built on its own (see the test below). The 3.1.5 update added `fmt` and `stb`,
which EbsdLib had needed since 3.0.

### Update `versions/baseline.json` ###

Set the `baseline` (and `port-version`) for the port to the same values as `ports/ebsdlib/vcpkg.json`:

    "ebsdlib": {
      "baseline": "3.1.5",
      "port-version": 0
    },

### Compute the `git-tree` hash and update `versions/e-/ebsdlib.json` ###

The `git-tree` value is the git object hash of the `ports/ebsdlib` directory. vcpkg uses it to find the port files
for a version, so it must match the committed files exactly. Finish editing `portfile.cmake` and `vcpkg.json` first,
then stage them and ask git for the tree hash:

    git add ports/ebsdlib
    git write-tree --prefix=ports/ebsdlib/

That prints one hash, for example `1b7c3fbc9cb0e4ce0fde54a28e08bde95898eb7f`. Add a new entry at the end of
`versions/e-/ebsdlib.json` with it:

    {
      "version": "3.1.5",
      "port-version": 0,
      "git-tree": "1b7c3fbc9cb0e4ce0fde54a28e08bde95898eb7f"
    }

Any later change to a file under `ports/ebsdlib` changes the tree hash. Run `git write-tree` again and update the
entry.

### Commit and check ###

    git add ports/ebsdlib versions
    git commit -s -m "[ebsdlib] Update to version X.Y.Z"

Check that the `git-tree` value matches the committed port directory. The two hashes must be the same:

    git rev-parse HEAD:ports/ebsdlib
    grep -A2 '"X.Y.Z"' versions/e-/ebsdlib.json

### Test the port from your local branch ###

Before you push, install the port from the local commit into an empty test directory. A git registry can be a local
path, so this tests the exact files the PR will hold: the version entry, the `git-tree`, the SHA512 and the build.
Use simplnx's registry configuration with two changes, and simplnx's triplets (the plain `arm64-osx` triplet is
static, and h5support fails with it):

    mkdir ebsdlib-port-test && cd ebsdlib-port-test
    # vcpkg-configuration.json: copy simplnx/vcpkg-configuration.json, then in the simplnx-registry entry set
    #   "repository": "/path/to/simplnx-registry"
    #   "baseline":   the full hash of your local commit (git -C /path/to/simplnx-registry rev-parse HEAD)
    # vcpkg.json:
    #   { "name": "ebsdlib-port-test", "version": "0.0.1",
    #     "dependencies": [ { "name": "ebsdlib", "version>=": "X.Y.Z" } ] }
    vcpkg install --triplet arm64-osx-dynamic --host-triplet arm64-osx-dynamic \
      --overlay-triplets=/path/to/simplnx/cmake/triplets --x-install-root=$PWD/vcpkg_installed

The plan vcpkg prints must name `ebsdlib ...@X.Y.Z` with your new `git-tree` hash. After the install,
`vcpkg_installed/arm64-osx-dynamic/include/EbsdLib/EbsdLibVersion.h` must hold the version and the
`EBSDLIB_COMMIT_HASH` value. If you change the port after the commit, amend the commit (the branch is not pushed yet)
and point the test's `baseline` at the new hash.

### Open the PR ###

Push the branch and open a PR into `master` of `bluequartzsoftware/simplnx-registry`. Don't push to `master`
directly. When the PR is merged (squash merge is fine), fetch and note the merged commit's hash:

    git fetch upstream
    git rev-parse upstream/master

simplnx needs **this** hash, not the hash of your local branch commit: a squash merge creates a new commit. The
`git-tree` values don't change, because they depend only on the file contents.

## 3. Update simplnx ##

* Create a branch in simplnx.
* Edit `simplnx/vcpkg-configuration.json`: in the registry entry for `simplnx-registry`, set `baseline` to the merged
  registry commit hash from step 2.
* Edit `simplnx/vcpkg.json`: in the `ebsd` feature, set the minimum version of `ebsdlib`:

      {
        "name": "ebsdlib",
        "version>=": "X.Y.Z"
      }

  Without this, the baseline gives the new version but the manifest still allows the old one.
* Edit `simplnx/conda/meta.yaml`: in `source`, set the `git_rev` of the EbsdLib entry to the new tag:

      - git_url: https://github.com/BlueQuartzSoftware/EbsdLib
        git_rev: vX.Y.Z

  The conda package does not use vcpkg. It builds EbsdLib (and H5Support) from the tag that this file names, so
  without this edit the conda package keeps the old version.
* Do a completely clean build of simplnx to test the port:
  * Leave `SIMPLNX_USE_LOCAL_EBSD_LIB` off, so the build uses the port and not a local EbsdLib checkout.
  * Give the build its own vcpkg installed directory (`-DVCPKG_INSTALLED_DIR=...`), so vcpkg installs the new port
    from scratch and no other build shares the directory.
  * Check in the configure output that vcpkg installs `ebsdlib` version `X.Y.Z` (a line such as
    `ebsdlib[core,hdf5,parallel]:arm64-osx@X.Y.Z`).
  * Run the OrientationAnalysis tests: `ctest -R "OrientationAnalysis::"`.
* Assuming everything works, commit and push the branch.
* Go to [https://www.github.com/bluequartzsoftware/simplnx](https://www.github.com/bluequartzsoftware/simplnx) and
  submit a PR for the change.
