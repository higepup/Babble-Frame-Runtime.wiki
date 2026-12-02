Pushing a version tag builds a release on GitHub's arm64 runners and publishes it as a GitHub release with its
`.sha256`, which `get.sh` and the runtime updater check:

```sh
git tag V1.4-Beta-1 && git push origin V1.4-Beta-1
```

- The tag is `Vx.x-Stage[-N]`, with Stage Alpha, Beta, RC or Release; anything else fails the build. Alpha, Beta
  and RC tags become pre-releases.
- Releases use the `release` profile and run the unit tests first ([`.github/workflows/build.yml`](https://github.com/higepup/Babble-Frame-Runtime/blob/feature/tuning-suite/.github/workflows/build.yml)).
- A release built in this repository updates only from this repository's releases (the build sets `update.repo` to
  it, through `-DBABBLE_UPDATE_REPO`), so an installed fork build is never replaced by an upstream one. A new
  release needs a higher version than the installed one.
- **Actions → Build → Run workflow** builds without a tag: a test build, or a release with a custom name, notes or
  a Steam upload.
- [`ci.yml`](https://github.com/higepup/Babble-Frame-Runtime/blob/feature/tuning-suite/.github/workflows/ci.yml) builds the dev and release profiles on every push to `main` or a
  `feature/` branch, and on pull requests.

ExecuTorch is cached per submodule commit, so only the first run (or one after an ExecuTorch bump) takes long.
