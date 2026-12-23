# Carried-over test suites

These directories are copies of upstream test suites, kept as close to upstream as possible so
that they can be re-synced. Local changes, if any, are listed below per suite.

| Directory | Upstream | Tag / commit | Licence |
|---|---|---|---|
| `phpt/` | https://github.com/mongodb/mongo-php-driver `tests/` (without the `drivers-evergreen-tools` submodule) | `2.5.8` / `af2aae91b8140114c1cf0ed894cbf1ac715e77a9` | Apache-2.0 |
| `phplib/tests/`, `phplib/phpunit.xml.dist`, `phplib/composer.json` | https://github.com/mongodb/mongo-php-library `tests/` (without submodules) | `2.5.1` / `f5fdaaf13c0f8f9b3e59ba52a47d430533858843` | Apache-2.0 |
| `spec/` (git submodule, not copied) | https://github.com/mongodb/specifications | `eb2ee1e529cf1c2fbf8bd54c32dc32c644306d0d` (the commit PHPLIB 2.5.1 pins) | CC BY-NC-SA 3.0 US |

The specifications repository is licensed CC BY-NC-SA 3.0 US, so its files are not copied into
this Apache-2.0 repository: `spec/` is a git submodule pinned to that commit (as PHPLIB does),
and `phplib/tests/specifications` is a symlink to it. Run `git submodule update --init` first.

## Re-syncing

```sh
rsync -a --delete --exclude drivers-evergreen-tools <mongo-php-driver>/tests/ tests/phpt/
rsync -a --delete --exclude drivers-evergreen-tools --exclude specifications <mongo-php-library>/tests/ tests/phplib/tests/
git -C tests/spec fetch origin <commit> && git -C tests/spec checkout <commit>
```

## Local changes

`phpt/`: from mongo-php-driver `c6309a00e` (PHPC-2736, "compressors" may be a list of strings,
after 2.5.8): `connect/compression-001.phpt`, `manager/manager-ctor-compressors-001.phpt` and
`manager/manager-ctor-compressors-error-001.phpt` added, `manager/manager-ctor_error-003.phpt`
updated.

`phpt/`: from mongo-php-driver `95e74ff85` (PHPC-2812 and PHPC-2813, foreach over BSON values
after unsetting their last dynamic property, after 2.5.8): `bson/bug2812-001.phpt` to
`bson/bug2812-004.phpt` and `bson/bug2813-001.phpt` added. From `04884070` and `5b6bbb0d`
(PHPC-2818, NUL characters in the username and password options):
`manager/manager-ctor-credentials-error-001.phpt` added.
