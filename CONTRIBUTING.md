# Publishing a schema

## Your repository
It must be public, with these files at its root:
- `manifest.toml`
- `schema.json`

## Submitting
1. Fork this repository and clone your fork.
2. Add your repo as a submodule, using an HTTPS URL:
   `git submodule add https://github.com/<you>/<repo>.git schemas/<id>`
3. Add your entry to `schemas.toml`:

       [<id>]
       submodule = "schemas/<id>"
       version = 1

4. Open a pull request.

## Rules
- One schema per pull request.
- The id uses lowercase letters, digits and hyphens, and never changes.
- `version` must match the one in your `manifest.toml`.
- Increase the version for every change.
