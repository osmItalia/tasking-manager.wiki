OSM Italia specific configurations and theme are build inside github actions pipeline, in fact every commit on the branch `osm-ita` generates a public docker image that can be accessed using the GitHub package registry.

Also every `tag` runs through the pipeline and generates a tagged image.

## How to ...
It's important to note that the reference branch for the customization is `osm-ita`, which is usually in sync with the main repository up to a specific version. It's advised to keep commits that provide fixes and workaround to known issues first, as they are likely to be fixed in a future release of the tasking manager. The latest commits should actually provide the theme customizations; it's also advised to keep as few commits as possible, in order to simplify future rebasing.

### Update theme
If you need to update the theme clone the repository and update the variables in https://github.com/osmItalia/tasking-manager/blob/osm-ita/frontend/src/assets/styles/_variables.scss. Create a new commit in the branch `osm-ita` and push it: this will build a new image tagged with the commit SHA and a tag `osm-ita`.

```
git clone https://github.com/osmItalia/tasking-manager.git
git fetch origin osm-ita
git checkout osm-ita
# update code
git add .
git commit -m "description"
git push
```

### Release a tagged version
Tagging is useful to keep track of the previous versions that were released (along with the customizations) so that we have the ability to rollback in case of problems with the new release. Tags should keep the same version number as `hotosm/tasking-manager` and add `-osmit` suffix (example: based on the v5.5.1 -> v5.5.1-osmit). It's advised not to create multiple tags over the same release and not to override existing tags, instead, deployment should rely on the commit SHA.

```
git tag v5.5.1-osmit
git push --tags
```