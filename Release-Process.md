## Goals

* Keep master branch in a working state
* Deliver the stable version to user safely

## Dapr CLI - release steps
1. Create branch `release-<major>.<minor>` from `master` and push the branch. e.g. `release-0.1`
2. Add release candidate version tag(with suffix `-rc.0` e.g. `v0.1.0-rc.0`) and push the tag
```
$ git tag "v0.1.0-rc.0" -m "v0.1.0-rc.0"
$ git push --tags
```
3. Test and validate the functionalities with the specific version
   - Download the [latest Dapr CLI](https://github.com/dapr/cli/releases) and install it to `/usr/local/bin/` or `c:\dapr\` based on your OS.
4. If there are regressions and bugs, 
   * Fix them in release-* branch and merge back to master
   * Create new release candidate version tag(with suffix `-rc.1`, `-rc.2`, etc)
   * Repeat 4 and 5 until all bugs are fixed
5. Add the final release version tag without `*-rc.*`
```
$ git tag "v0.1.0" -m "v0.1.0"
$ git push --tags
```

## Dapr - release steps
1. Create branch `release-<major>.<minor>` from `master` and push the branch. e.g. `release-0.1`
2. Add release candidate version tag(with suffix `-rc.0` e.g. `v0.1.0-rc.0`) and push the tag
```
$ git tag "v0.1.0-rc.0" -m "v0.1.0-rc.0"
$ git push --tags
```
3. GitHub Actions creates new build and push the images with only version tag
   * docker image: daprio/dapr:{semver} : `daprio/dapr:v0.1.0-rc.0`
4. Test and validate the functionalities with the specific version
5. If there are regressions and bugs, 
   * Fix them in release-* branch and merge back to master
   * Create new release candidate version tag(with suffix `-rc.1`, `-rc.2`, etc)
   * Repeat 4 and 5 until all bugs are fixed
6. (Required only for [Dapr Release](https://github.com/dapr/dapr/releases)) If all bugs are fixed, create release note under [./docs/release_note](https://github.com/dapr/dapr/tree/master/docs/release_notes) : `v0.1.0.md`
   - Currently, the release notes for CLI and SDKs are not required
7. Add the final release version tag without `*-rc.*`
```
$ git tag "v0.1.0" -m "v0.1.0"
$ git push --tags
```
8. Once you push the tag, GitHub Actions will build and publish release to GitHub Release

### Patch release
1. Work in `release-*` branch
2. Add tag with [patch] version such as `v0.1.1-rc.0`

### Published artifacts

#### Release Dapr Docker Images

* DockerHub Organization
  - Dapr Runtime : https://hub.docker.com/u/daprio
  - Dapr Samples : https://hub.docker.com/u/dapriosamples

* Integration build release
  - Linux AMD64/ARM : Publish docker image with `edge` tag. e.g. `daprio/dapr:edge`

* Official build release
  - Linux AMD64/ARM: publish docker image with `v{semver}` tag and `latest` tag

## docs repo - release steps
1. Pull the latest docs master branch
2. Add version tag and push the tag
```
$ git tag "v0.1.0" -m "v0.1.0"
$ git push --tags
```
3. Add doc and runtime versions [docs versions](https://github.com/dapr/docs#document-versions) in README.md in master branch

### Patch release
1. Add tag with [patch] version such as `v0.1.1` in master branch

## samples repo - release steps
1. Pull the latest samples master branch
2. Create branch release-<major>.<minor> from master and push the branch. e.g. release-0.1
3. Update all docker image tags to `<major>.<minor>.<patch>` in the deployment yaml files and commit the changes.
4. Add version tag and push the tag
```
$ git tag "v0.1.0" -m "v0.1.0"
$ git push --tags
```
5. GitHub Actions creates and pushes the images with version tag
6. Add [samples and runtime versions](https://github.com/dapr/samples#supported-dapr-runtime-version) in README.md in master branch 

### Patch release
1. Add tag with [patch] version such as `v0.1.1` in release branch `release-0.1`