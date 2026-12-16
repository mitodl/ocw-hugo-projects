# ocw-hugo-projects

Hugo project templates, called starters, for the kinds of site
[`ocw-studio`](https://github.com/mitodl/ocw-studio) creates and publishes. Each
starter tells `ocw-studio` what content a site of that kind has and how editors
edit it, and gives Hugo the configuration to build the site with the themes in
[`ocw-hugo-themes`](https://github.com/mitodl/ocw-hugo-themes).

This repo holds configuration only. Layouts, templates and assets are in
`ocw-hugo-themes`, and site content is in each site's own git repo, which
`ocw-studio` writes.

## Layout

Each top-level folder holds the configuration for one kind of site. For a
starter, the folder name is the starter's slug:

| Folder          | What it builds                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| `ocw-www`       | The OCW home page site (the root website)                                                                          |
| `ocw-course-v2` | OCW course sites                                                                                                   |
| `ocw-course-v3` | Not a starter: the Hugo configuration for a second build of `ocw-course-v2` sites with the `course-v3` theme (QA and Production) |

A starter folder can hold three files:

- `ocw-studio.yaml` is the site configuration `ocw-studio` reads: the content
  types (collections), their fields and widgets, and the site's URL settings.
  `ocw-studio` stores it as a `WebsiteStarter` record, uses it for the editing
  UI and validates it against its
  [site config schema](https://github.com/mitodl/ocw-studio/tree/master/websites/config_schema).
  Hugo does not read it.
- `config.yaml` is the Hugo configuration for the site as served online. Among
  other things, its `theme` list names the `ocw-hugo-themes` themes the site is
  built with.
- `config-offline.yaml` is the Hugo configuration for the offline build, the
  copy of the site that is zipped for download. It uses the offline themes and
  relative URLs.

Site pipelines in `ocw-studio` check this repo out and run Hugo with
`--config` pointing at `<slug>/config.yaml` for the online build and
`<slug>/config-offline.yaml` for the offline build, where `<slug>` is the site's
starter slug.

`ocw-course-v3` has no `ocw-studio.yaml`, because no site uses it as its
starter. `ocw-studio` builds each site whose starter is the default course
theme (`OCW_DEFAULT_COURSE_THEME`, `ocw-course-v2`) once more for each theme
in `OCW_EXTRA_COURSE_THEMES`, which is `ocw-course-v3` in QA and Production.
Those extra pipelines use `ocw-course-v3/config.yaml` and
`ocw-course-v3/config-offline.yaml` with the content the `ocw-course-v2`
starter defines.

`ocw-hugo-themes` also reads these files. Its CI and its pull request preview
builds check out this repo's `main` branch and use the `ocw-course-v2`,
`ocw-course-v3` and `ocw-www` Hugo configurations. `yarn start` in local
development uses a checkout of this repo next to `ocw-hugo-themes`, and clones
one if it is missing. See the `ocw-hugo-themes` README.

## What happens when a change is released

Merging to `main` does not change what `ocw-studio` uses in any deployed
environment, though `ocw-hugo-themes` CI and pull request previews pick it up
straight away, and a local `ocw-studio` follows `main`. A change takes effect when it is
released (see [Releasing](#releasing)):

- **Editors.** The release tag makes GitHub call the `ocw-studio` starter
  webhook, which reads every `ocw-studio.yaml` at the tagged commit and updates
  the matching `WebsiteStarter` records. New or changed fields and collections
  appear in the editing UI as soon as the sync finishes. An `ocw-studio.yaml`
  that fails validation is logged and skipped, and that starter keeps its old
  configuration.
- **Existing content.** The sync replaces the starter's configuration and
  nothing else; it does not migrate content. A renamed or removed field's
  values stay in each content item's stored metadata under the old key. Editors
  no longer see them, but they are still written to the site's front matter,
  and a renamed field starts out empty. Content items record their collection's
  `name`, so items of a renamed collection no longer match it. Moving a starter
  to a new folder creates a new starter; existing sites keep the old one, and
  their pipelines then look for a folder that no longer exists.
- **Site builds.** The site and mass build pipelines clone this repo at the
  newest tag the environment follows, so a changed `config.yaml` or
  `config-offline.yaml` applies to the next build of each site. The online
  mass build pipelines (other than sync-with-delete ones) also watch for a new tag and, when unpaused, start
  rebuilding and republishing the sites they cover. A site no mass build
  rebuilds shows the change when it is next published.

CI and QA follow release tags; Production follows `production/` tags, which
exist only after a release is promoted. How `ocw-studio` follows the tags is in
[Following release tags](https://github.com/mitodl/ocw-studio#following-release-tags-of-ocw-hugo-themes-and-ocw-hugo-projects)
in the `ocw-studio` README.

## Adding a starter

1. Add a folder whose name is the new starter's slug: at most 30 characters
   of letters, numbers, hyphens and underscores. Put `ocw-studio.yaml`,
   `config.yaml` and `config-offline.yaml` in it. Every site pipeline runs both
   an online and an offline build, so both Hugo configurations are needed.
2. Write `ocw-studio.yaml` against the `ocw-studio`
   [site config schema](https://github.com/mitodl/ocw-studio/tree/master/websites/config_schema).
   The existing starters are working examples.
3. Point `theme` in `config.yaml` and `config-offline.yaml` at themes that
   exist in `ocw-hugo-themes`. If the new kind of site needs its own layouts,
   add and release that theme in `ocw-hugo-themes` first.
4. Release this repo. The webhook creates a `WebsiteStarter` with the folder
   name as its slug and name, and the status `active`, so it is offered when
   creating a new site in that environment straight away: in CI and QA on
   release, and in Production on promotion. Its display name and status can
   be changed in the `ocw-studio` Django admin. If another starter in that `ocw-studio`
   already has the slug, the sync adds a numeric suffix, and site pipelines
   will not find the folder, so choose an unused slug.

Nothing else registers a starter: `ocw-studio` finds it by its
`ocw-studio.yaml`, and site pipelines find its Hugo configuration by the slug.
Some `ocw-studio` behavior is tied to specific starter slugs or site names,
though, such as the course starter (`OCW_COURSE_STARTER_SLUG`), the root website
(`ROOT_WEBSITE_NAME`) and the extra course themes above. A starter that needs
behavior like that needs a change in `ocw-studio` or its settings in
`ol-infrastructure`. To build or preview it locally with `yarn start` in
`ocw-hugo-themes`, that repo needs a change too, since it only knows the
existing course and www configurations.

## Releasing

Releases are tags only. There is no `release` or `release-candidate` branch to merge into: the Concourse release workflow cuts a release from `main`, and the `/doof` Slack command drives it. The Slack steps are the same as for [`ocw-hugo-themes`](https://github.com/mitodl/ocw-hugo-themes#releasing), with `ocw-hugo-projects` in place of `ocw-hugo-themes`. Both repos share the `#doof-ocw-hugo-themes` channel, where the bot announces releases of either. The theme-assets and `static/hash.txt` checks there do not apply: that hash identifies an `ocw-hugo-themes` commit, and nothing built from this repo changes it. The general workflow is on the [Concourse release workflow handbook page](https://engineering.ol.mit.edu/handbook/delivering/release-process/concourse-release-workflow/).

What matters for this repo:

- A version is a calendar version, `YYYY.M.D.N`, for example `2026.11.5.1`. It lives in `VERSION` and the release workflow bumps it. Do not edit it by hand.
- The starter configurations (`*/ocw-studio.yaml`) reach `ocw-studio` through tags. A release tag (`2026.11.5.1`) is what CI and QA follow. A `production/` tag (`production/2026.11.5.1`) is what production follows, and only the workflow creates one, after the release issue is approved and closed. Merging to `main` does not change what any deployed environment uses.
- Pushing a tag makes GitHub call the `ocw-studio` starter webhook, which syncs every `ocw-studio.yaml` at that tag, but only when it is the newest matching tag. The release itself builds nothing, but an unpaused online mass build pipeline starts rebuilding and republishing sites when it sees the new tag (see [What happens when a change is released](#what-happens-when-a-change-is-released)). See [Following release tags](https://github.com/mitodl/ocw-studio#following-release-tags-of-ocw-hugo-themes-and-ocw-hugo-projects) in the `ocw-studio` README.
- To cut a release: merge to `main`, run `/doof preview ocw-hugo-projects`, then `/doof release ocw-hugo-projects`. To verify it, check in the QA `ocw-studio` that the starters your change touched have the new configuration (the QA webhook syncs them from the release tag), then check your boxes in the release issue. Promote with the button, `/doof promote ocw-hugo-projects`, or by closing the issue. To confirm a promotion, check that the `production/<version>` tag exists: `git ls-remote --tags origin 'production/*'`.
- The same commands as for `ocw-hugo-themes` apply: `release-status`, `release-notes`, `release ... supersede <version>`, `abandon` and `hotfix`.
- Release notes are in `CHANGELOG.md`, which each release updates. `RELEASE.rst` is no longer updated.
- Never create or move a release or `production/` tag by hand.

## Linting and formatting

We use [prek](https://prek.j178.dev/) to ensure that, at the
least, our checked-in files are valid YAML files. It reads `.pre-commit-config.yaml`.

Install the version pinned in `.github/workflows/autofix.yml`:

```sh
uv tool install prek==0.5.3
prek install -f
```

`prek install -f` replaces an existing pre-commit git hook, if one is installed.

Then you can run the hooks by doing

```sh
prek run --all-files
```

To run only some hooks e.g for the formatter only

```sh
prek run yamlfmt --all-files
```

The `prek` check runs these hooks on PRs and pushes to `main` through GitHub
Actions. On PRs, when the hooks' own fixes make every hook pass,
[autofix.ci](https://autofix.ci/) pushes them as one commit. It refuses fixes to
files under `.github/`, so fix those locally.
