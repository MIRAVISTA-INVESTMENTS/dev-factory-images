# dev-factory-images

The build image of the Software Factory, `ghcr.io/miravista-investments/dev-factory-base`, and the list of tool versions to prewarm. The design is described in [dev-factory](https://github.com/MIRAVISTA-INVESTMENTS/dev-factory).

The image holds only Ubuntu, system libraries and mise. Tools such as Rust and Go are not part of it: mise installs them into `/tools`, a folder mounted from the machine, at the versions given in the project repository.

This repository is public, so that the setup script can read `warm-tools.txt` without keys. It must contain no secrets and no project code.

## Publish a new version

Push a tag named after the year and month, for example `2026.12`. A rebuild within the same month gets a third number: `2026.12.1`. A published tag is never reused, and there is no `latest`.

```bash
git tag 2026.12
git push origin 2026.12
```

Then change the version in the setup script of each Claude cloud environment.

## Change the prewarmed versions

Edit `warm-tools.txt`: one line, `tool@version` separated by spaces. No new image is needed. Everyone gets the update when their environment snapshot expires, within about two days.

## Check locally

```bash
docker build -t dev-factory-base:test .
docker run --rm -v "$(mktemp -d)":/tools dev-factory-base:test mise install $(cat warm-tools.txt)
```
