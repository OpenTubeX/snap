# OpenTubeX Snap

The OpenTubeX Snap for `amd64` and `arm64`, published to the
[Snap Store](https://snapcraft.io/opentubex). It uses strict confinement and the
`core26` base.

## Install

[snap.opentubex.org](https://snap.opentubex.org) has the install commands,
including how to switch to development builds. Each release also has `.snap`
files on [GitHub Releases](https://github.com/OpenTubeX/snap/releases).

## Channels

| Channel | Contents                                                 |
| ------- | -------------------------------------------------------- |
| `beta`  | The latest release                                       |
| `edge`  | The latest nightly, or the latest release if it is newer |

A release goes to both channels and a nightly only goes to `edge`.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
packages, it sends this repository an `opentubex-release` or `opentubex-nightly`
dispatch with the tag. The **Build and publish Snap** workflow then:

1. downloads the release's `amd64` and `arm64` `.deb` files and sets the Snap
   version;
2. builds both architectures;
3. uploads both Snaps to the Store and releases them to their channels. If the
   Store holds a revision for manual review, the workflow fails;
4. attaches the Snaps to a GitHub release. Nightlies are prereleases, and only
   the five newest are kept.

You can also run the workflow manually. Without a `releaseTag` it builds the
latest release. A manual run attaches the Snaps to the GitHub release and keeps
them as workflow artifacts, and only uploads them to the Store with `publish`
enabled. Releases then go to the selected `channel` and nightlies to `edge`. Use
a run without `publish` to test packaging changes.

If the GitHub release for a tag is immutable and already has both Snaps, a rerun
keeps them and only uploads the new build to the Store. To replace the
downloads, publish a new tag.

## Landing page

The landing page is in `pages/`. The **Deploy GitHub Pages** workflow deploys it
when it changes on `main`. `style.css`, `site.js`, `mark.svg`, and `fonts/` are
the same in every OpenTubeX package repository, so copy changes to them to the
others.

## Maintainer setup

- The `SNAPCRAFT_STORE_CREDENTIALS` secret holds Store credentials limited to
  this Snap. Create them with an account that can publish `opentubex`:

  ```sh
  snapcraft export-login \
    --snaps=opentubex \
    --channels=stable,candidate,beta,edge \
    --acls=package_access,package_push,package_update,package_release \
    snapcraft-login.txt
  ```

- GitHub Pages uses GitHub Actions as its source, with `snap.opentubex.org` as
  the custom domain. Its DNS `CNAME` record points to `opentubex.github.io`.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.
- The weekly **Token expiry** workflow opens an issue in OpenTubeX/OpenTubeX
  when the Store credentials expire within 30 days or stop working.

## Tests

The **Validate release workflow** workflow runs the workflow tests on every push
and pull request:

```sh
python3 -m unittest discover -s tests -v
```
