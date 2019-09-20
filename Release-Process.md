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
   * Fix them in release-* branch and merge back to master
   * Create new pre-release version tag(with suffix `-alpha.1`, `-alpha.2`, etc)
   * Repeat 5 and 6 until all bugs are fixed
7. If all bugs are fixed, create release note under [./docs/release_note](https://github.com/actionscore/actions/tree/master/docs/release_notes) : `v0.1.0-alpha.2.md`
8. Run Actions Release manually on the pipeline.
   * Go to Azure Pipeline
   * Run pipeline
   * Put `refs/tags/[version]` to `Branch/tag`
   * Add `LATEST_RELEASE` variable with `true` value
   * Start Release

## Patch release
1. Work in `release-*` branch
2. Add tag with [patch] version such as `v0.1.1-alpha.0`

## Published artifacts

### Release Actions binaries for standalone users

* Integration build release
  - Upload zipped binaries to `release/edge` in actionsreleases blob storage.

* Official build release
  - Upload zipped binaries to `release/v{semver}`
  - Update all files in `release/latest` in actionsrelease blob storage (only if git version tag is created)

### Release Actions Docker Images

* Integration build release
  - Linux AMD64 : Publish docker image with `edge` tag. e.g. `actionscore/actions:edge`
  - Linux ARM : Publish docker image with `edge-arm` tag. e.g. `actionscore/actions:edge-arm`

* Official build release
  - Linux AMD64: publish docker image with `v{semver}` tag and `latest` tag
  - Linux ARM: publish docker image with `v{semver}-arm` tag and `latest-arm` tag

### Release Helm manifest

* Integration build release	
  - Modify the helm template to point the actions docker image to `actionscore/actions:edge` and generate manifest
  - Upload manifest to `manifest/edge` in actionsreleases blob storage

* Official build release
  - modify actions image location to `actionscore/actions:v{semver}` in helm manifest and upload the manifest under `manifest/v{semver}` and `manifest/latest` in actionsreleases blob storage

### GitHub Release

Only official build release will be released to [GitHub Release](https://github.com/actionscore/actions/releases)
