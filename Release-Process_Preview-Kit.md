# Release Process - Preview Kit

[Actions Preview Kit Release](https://dev.azure.com/azure-octo/Actions/_build?definitionId=14&_a=summary) pipeline is scheduled at 11:00 PM PST from Monday to Friday. This will not release preview kit to [Preview Kit GitHub Release](https://github.com/actionscore/previewkit/releases), but it will update repo files to the latest.

## Instruction

1. Add new preview kit release note under [preview/release_note](https://github.com/actionscore/previewkit/tree/master/docs/preview/release_notes)
   * Release note filename : v{semver}.md e.g. v0.2.0.md

2. Update the below files in [actionscore/previewkit](https://github.com/actionscore/previewkit/) repo
   * https://github.com/actions/previewkit/README.md
   * https://github.com/actions/previewkit/doc/README.md

3. Run [Actions Preview Kit Release](https://dev.azure.com/azure-octo/Actions/_build?definitionId=14&_a=summary) pipeline manually or wait until 11:00PM PST

## Validation

1. Go to [Preview Kit GitHub Release](https://github.com/actionscore/previewkit/releases)
2. Check if release note and version is correct
3. Validate Assets