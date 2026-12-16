# dev-factory-images

The build images of the Software Factory and the list of tool versions to prewarm. The design is described in [dev-factory](https://github.com/MIRAVISTA-INVESTMENTS/dev-factory).

| Folder | Image | What is in it |
| --- | --- | --- |
| [base/](base/Dockerfile) | `ghcr.io/miravista-investments/dev-factory-base` | Debian Trixie, system libraries and mise |

Tools such as Rust and Go are not part of the image: mise installs them into `/tools`, a folder mounted from the machine, at the versions given in the project repository. The Cargo and Go caches are kept there too, so they survive from one command to the next.

The setup script of the Claude cloud environment builds the image from the `Dockerfile` at a version tag; the package published to GHCR is private. This repository is public, so that the script can read the `Dockerfile` and `warm-tools.txt` without keys. It must contain no secrets and no project code.

## Publish a new version

Push a tag named after the year and month, for example `2026.12`. A rebuild within the same month gets a third number: `2026.12.1`. A published tag is never reused, and there is no `latest`. One tag publishes all the images.

```bash
git tag 2026.12
git push origin 2026.12
```

Then change the version in the setup script of each Claude cloud environment.

## Add an image

Create a folder with a `Dockerfile` in it, add the folder name to `matrix.image` in [the workflow](.github/workflows/publish.yml) and add a row to the table above. The image is named `dev-factory-<folder>`.

## Change the prewarmed versions

Edit `warm-tools.txt`: one line, `tool@version` separated by spaces. No new image is needed. Everyone gets the update when their environment snapshot expires, within about two days.

## Update mise

Change `MISE_VERSION` in [base/Dockerfile](base/Dockerfile) and publish a new version. Take a [release](https://github.com/jdx/mise/releases) that is at least two days old.

## Check locally

```bash
docker build -t dev-factory-base:test base
docker run --rm -v "$(mktemp -d)":/tools dev-factory-base:test mise install $(cat warm-tools.txt)
```

Behind a proxy that re-signs HTTPS, as in the Claude cloud, give the build its CA bundle with `--secret id=ca,src=<file>`. The bundle is used only while mise is installed and is not kept in the image.
