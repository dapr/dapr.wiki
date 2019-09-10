## Goals

* Keep master branch in a working state
* Deliver the stable version to user safely

## Release Steps
1. Endgame starts
2. Create branch `release-<major>.<minor>` from `master` and push the branch. e.g. `release-0.1`
3. Add pre-release version tag(with suffix `-alpha.0` e.g. `v0.1.0-alpha.0`) and push the tag
```
$ git tag "v0.1.0-alpha.0" -m "v0.1.0-alpha.0"
$ git push --tags
```
4. Azure pipeline creates new build and push the images with only version tag
   * docker image: actionscore/actions:v{semver} : `actionscore/actions:v0.1.0-alpha.0`
   * binaries: release/v{semver} in actionsreleases blob storage 
   * helm chart: manifest/v{semver}
5. Test and validate the functionalities with the specific version
6. If there are regressions and bugs, 
   1) Fix them in release-* branch and merge back to master
   2) Create new pre-release version tag(with suffix `-alpha.1`, `-alpha.2`, etc)
   3) Repeat 5 and 6 until all bugs are fixed
7. If all bugs are fixed, create release note under [./docs/release_note](https://github.com/actionscore/actions/tree/master/docs/release_notes) : `v0.1.0-alpha.2.md`
8. Run Actions Release manually on the pipeline.

## Patch release
1. Work in `release-*` branch
2. Add tag with [patch] version such as `v0.1.1-alpha.0`