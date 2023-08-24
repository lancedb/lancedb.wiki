LanceDB uses a monorepo to store the bindings for all languages we support (Python, Rust, JavaScript). This page explains how we handle releases for the repository.
## Prerequisite
- make sure Cargo.toml has the latest version of lance 
- make sure python/pyproject.toml has the latest version of pylance 
If not, bump up the lance version to the latest release first. 

## Python

- Trigger the [Python - Create release commit](https://github.com/lancedb/lancedb/actions/workflows/python-make-release-commit.yml) workflow.
   - It will create a tag with the format `python-v0.0.1`
   - Double check that the commit script only updated the version number of our libraries
- Wait until the top of main is green
- Create a GitHub release
   - From LanceDB repo home, click on "Releases" -> "Draft a new release" -> "Choose a tag"
   - Choose the tag created by the ‘Python - Create release commit’ task
   - On the "previous tag", choose the last tag that starts with `python-`
   - Generate the release notes
      - If upgrading lance, make sure to include changes made there too
- Wait until the [PyPI Publish](https://github.com/lancedb/lancedb/actions/workflows/pypi-publish.yml) workflow finishes.
- Post an announcement on Discord, if it is a big release coordinate to have it highlighted on Twitter/LinkedIn.

## Node.js / Rust
- Trigger the [Create release commit ](https://github.com/lancedb/lancedb/actions/workflows/make-release-commit.yml) workflow.
   - It will create a tag with the format `v0.0.1`
   - Double check that the commit script only updated the version number of our libraries
- Create a GitHub release
   - From LanceDB repo home, click on "Releases" -> "Draft a new release" -> "Choose a tag"
   - Choose the previously created tag
   - On the "previous tag", choose the last tag that starts with `v`
   - Generate the release notes
       - If upgrading lance, make sure to include changes made there too
- Wait until the [NPM Publish](https://github.com/lancedb/lancedb/actions/workflows/npm-publish.yml) workflow finishes.
- Wait until the [Cargo Publish](https://github.com/lancedb/lancedb/actions/workflows/cargo-publish.yml) workflow finishes

## Make an announcement in our Discord channel about the latest release