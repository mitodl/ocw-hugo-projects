# AGENTS.md

Instructions for coding agents working in this repository. For background,
setup and the full release procedure, read [README.md](README.md); this file
does not repeat it.

## What this repo is

Hugo starter projects for MIT OpenCourseWare (OCW). Each starter pairs a
content-editing configuration that `ocw-studio` (mitodl/ocw-studio) loads with
Hugo configurations that site builds use alongside the themes in
`ocw-hugo-themes` (mitodl/ocw-hugo-themes). There is no application code here:
every change is YAML that another repository reads.

## Layout

- `ocw-course-v2` and `ocw-www` are starters: the folder name is the starter
  slug in `ocw-studio`, and site pipelines build with `<slug>/config.yaml`.
  `ocw-course-v3` is not a starter; it is the Hugo configuration for the extra
  `course-v3` build of `ocw-course-v2` sites (see [Layout](README.md#layout)).
  Renaming a folder creates a new starter rather than renaming the existing
  one.
- `<starter>/ocw-studio.yaml`: the `ocw-studio` editing config (collections,
  fields, widgets, `site-url-format`). `ocw-course-v3` has none.
- `<starter>/config.yaml` and `<starter>/config-offline.yaml`: Hugo configs for
  the online and offline builds. `theme:` names theme folders in
  `ocw-hugo-themes`, and `security.funcs.getenv` allowlists the environment
  variables theme templates may read.
- Root: `VERSION` (current release), `pyproject.toml` (bump-my-version config),
  `CHANGELOG.md`, `RELEASE.rst` (frozen), `.pre-commit-config.yaml`,
  `.yamllint`, `.github/workflows/` (`autofix.yml` runs prek;
  `actions-static-analysis.yml` runs zizmor on workflow changes).

## Validate

Run `prek run --all-files` before finishing (install steps are in
[Linting and formatting](README.md#linting-and-formatting)). It runs basic file
checks including `check-yaml`, `yamlfmt` (2-space mappings, 4-space sequences, offset 2,
width 80) and `yamllint` (`.yamllint`), plus zizmor for workflows. Let `yamlfmt`
reformat files rather than hand-formatting them. `ocw-studio` validates each
`ocw-studio.yaml` against its schema at
`websites/config_schema/site-config-schema.yml` when it syncs, and an invalid
file is logged and skipped, so check new keys or widgets against that schema.

## Blast radius

What a release changes, and what happens to existing content, is in
[What happens when a change is released](README.md#what-happens-when-a-change-is-released).
For changes here:

- Once released, an `ocw-studio.yaml` change replaces that starter's config for
  every site using it, with no content migration. Treat renaming or removing a
  field or collection as a data change, not a config edit.
- Content records store the collection's (or singleton file's) `name` as
  `type`, and field values in a `metadata` JSON keyed by field name. Saves
  merge new metadata into the old, so stale keys stay. `ocw-studio` also
  hardcodes some collection and field names (for example `page`, `resource`,
  `sitemetadata` in `websites/constants.py`, and `resourcetype`), so check its
  source before renaming anything.
- Field names are front matter keys that `ocw-hugo-themes` templates read (for
  example `resourcetype` and `primary_course_number` in
  `base-theme/layouts/partials/`). Search `ocw-hugo-themes` for a field before
  renaming or removing it, and plan the matching theme change.
- `site-url-format` is how `ocw-studio` derives a site's URL path from its
  metadata. A site keeps a URL path once one is set, so a change mainly affects
  sites that do not have one yet.
- A theme template that reads a new environment variable needs it added to
  `security.funcs.getenv` in each affected `config*.yaml`.

## Releases

Merging to `main` changes no deployed `ocw-studio` environment; those follow
release tags (see [Releasing](README.md#releasing)). But `ocw-hugo-themes` CI
and pull request previews build with this repo's `main` immediately, using the
`ocw-course-v2`, `ocw-course-v3` and `ocw-www` Hugo configs, so a broken
`config*.yaml` on `main` breaks every `ocw-hugo-themes` PR. To add a starter, follow
[Adding a starter](README.md#adding-a-starter). Never edit `VERSION` (or the
version in `pyproject.toml`) by hand, and never create or move a release or
`production/` tag. The release workflow updates
`CHANGELOG.md`; do not edit it in a PR. `RELEASE.rst` is no longer updated.

## Pull requests

This repo has no PR template of its own, so GitHub uses the `mitodl`
organization's default template. On PRs, autofix.ci commits hook fixes
when they make every hook pass, but it refuses changes under `.github/`, so run
prek locally for workflow edits.
