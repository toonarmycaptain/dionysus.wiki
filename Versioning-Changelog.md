As much as possible this project will follow [Semantic Versioning](https://semver.org/). This means that the initial release is `v0.1.0-alpha`, and the following release with updated docs/minor revisions, will be `v0.1.0-alpha.1`, `-alpha.2` etc. Next releases with updated/additional features/bugfixes will be `v0.1.1-alpha`, `v0.1.2-alpha` as appropriate.

Ideally the version change detail in [setup.py](https://github.com/toonarmycaptain/dionysus/blob/master/setup.py) will be pushed with the PR from `development` with the changes, and an updated [CHANGELOG.md](https://github.com/toonarmycaptain/dionysus/blob/master/CHANGELOG.md), at least for major PRs, but this will be forgotten from time to time. In either case, the commit/PR with the version iteration commit will be the last commit for that release, and `Iterate version to [version tag].` will be in the commit message.

## Changelog
Changes will be tracked in [CHANGELOG.md](https://github.com/toonarmycaptain/dionysus/blob/master/CHANGELOG.md) in format broadly consistent with  [https://keepachangelog.com](https://keepachangelog.com).
Initially changes will be added to the `[Unreleased]` tag, before being added to the changes in the next release.
That is, each new release will be added to the changelog with form:
```
## [Unreleased]
    - Changes to be noted under this tag when pushed/completed, moved to new release version section at release time.

## [version_tag without 'v' prefix] - date YYYY-MM-DD
### Added
- Something added
    - Any desired subheadings
    -  or details
### Changed
- Something changed.
    - With a subheading.
- Another change with no subheading.
### Fixed
- Bugfixes
### Depreciated
- For any depreciated features to be removed in a future release.
    - Optional note when that removal will take place, if known.
### Removed
- Removed features
```
eg:
```
## [0.1.1-alpha] - 2018-12-12
### Added
- OS native file select dialogue
    - Add `select_file_dialogue` GUI using Tkinter.
    - Implement GUI dialogue for avatar selection. Resolves #79.
### Changed
- Avatar image file now copied to app-data folder.
    - Add `file_copy` function.
    - Implement in `copy_avatar_to_app_data` func. Resolves #67.
### Fixed
- Fix bug student with no score passed to chart generator, causing error.
### Removed
- Removed TODO file depreciated in favour of using issues, implementing a CHANGELOG.md
```