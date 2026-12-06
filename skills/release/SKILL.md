---
name: release
description: Release a new version of a Blender add-on on Project LEUC. Bumps the version in bl_info and blender_manifest.toml, drafts the changelog from the git commits since the last release for the developer to edit, then publishes it with the projectleuc publish_version tool. Use when the developer says release, ship, publish or bump a version of their add-on.
---

# Release a Blender add-on version

Work in the add-on's repository. The `projectleuc` MCP server must be connected
(its tools are `list_addons`, `get_addon` and `publish_version`). If it is not,
tell the developer to set `PROJECTLEUC_TOKEN` and see
https://projectleuc.com/docs/claude, then stop.

Nothing reaches users until step 6. Every step before it is local and can be undone.

## 1. Find the add-on and its current version

- Find the version sources: `blender_manifest.toml` (`version = "X.Y.Z"`) and the
  `bl_info` dict in the add-on's `__init__.py` (`"version": (X, Y, Z)`). An add-on
  may have either or both. If they disagree, say so and ask which is right.
- Find the Project LEUC add-on id. Look for it in the code first (the update
  checker module is usually configured with an `addon_id`), otherwise call
  `list_addons` and match on name. Ask if more than one could fit.
- Call `get_addon` with that id to see the latest published version on each channel.

## 2. Find the last release

In order of preference:
1. The newest git tag that matches the latest published version (`vX.Y.Z` or `X.Y.Z`).
2. The commit that last changed the version line to that value:
   `git log -n 1 --format=%H -G "version" -- blender_manifest.toml __init__.py`,
   checked against the published version.
3. If neither is found, ask the developer which commit the last release was.

## 3. Pick the new version

List the commits since the last release:

```
git log <last-release>..HEAD --no-merges --format="%h %s%n%b"
```

Suggest a bump from them (breaking changes: major; features: minor; fixes only:
patch) and ask the developer to confirm the version and the channel (stable,
beta or alpha; default stable). The version must be plain `MAJOR.MINOR.PATCH`:
Blender rejects anything else in `blender_manifest.toml`. It must be higher than
the latest version on that channel.

## 4. Draft the changelog

Write a short Markdown changelog from the commits, for users rather than for
developers:
- group under **New**, **Improved** and **Fixed** (drop empty groups);
- one line per user-visible change, in plain words;
- leave out refactors, CI, tests, docs and version-bump commits.

Show the draft and ask the developer to edit it. Use their final text exactly.
Also ask whether this is a critical update (default: no).

## 5. Bump the version locally

- `blender_manifest.toml`: `version = "X.Y.Z"`.
- `bl_info` in `__init__.py`: `"version": (X, Y, Z)`.

Change only those lines. Show the diff. Do not commit, tag or push unless the
developer asks; offer to commit with the message `Release X.Y.Z` and tag `vX.Y.Z`.

## 6. Publish

Show exactly what will be sent: add-on id, version, channel, update type,
critical or not, and the changelog. Publishing reaches every user of the add-on
on their next update check, so wait for an explicit yes, then call
`publish_version` with `addon_id`, `version`, `channel`, `changelog`,
`update_type` (major, minor or patch, from step 3) and `is_critical`.

If it fails, report the error as given and change nothing else. If the version
already exists on that channel the call replaces its changelog; say so before
calling if `get_addon` shows that version.

Afterwards, remind the developer to upload the new build wherever their add-on
is downloaded from, if they have not already.
