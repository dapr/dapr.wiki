Actions is deployed to docker registry and GitHub release via azure pipelines automatically.

## Release Steps
1. Endgame started
2. Created the initial release note under [./docs/release_note](https://github.com/actionscore/actions/tree/master/docs/release_notes) : `./docs/release_notes/v1.0.0-alpha.md`
3. Checkout from master to `release-{semver}` branch without versioning tag: `release-v1.0.0` without `-alpha`
4. Push `release-{semver}` branch
5. Azure pipelines is triggered to build new image
   * docker image: actionscore/actions:v{semver}-{tag} : `actionscore/actions:v1.0.0-alpha`
   * binaries: release/v{semver}-{tag} in actionsreleases blob storage 
   * helm chart: manifest/v{semver}-{tag}
6. Bug bash with the specific version tag instead of using `:latest` tag build
7. Fix all issues during bug bash
8. When there are no more additional critical issues, finalize the [release note](https://github.com/actionscore/actions/tree/master/docs/release_notes)
9. Release version tag `v{semver}-{tag}` : `v1.0.0-alpha`
```
git tag v1.0.0-alpha
git push upstream v1.0.0-alpha
```
10. Azure pipelines builds new binaries and push docker images with `latest` and `latest-arm` tag
