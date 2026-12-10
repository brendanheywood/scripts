For Moodle PHPUnit in Docker, after a code or version change run `php public/admin/tool/phpunit/cli/util.php --upgrade` (the delta upgrade) rather than a full `php public/admin/tool/phpunit/cli/init.php`.

In dev, if `util.php --upgrade` fails with "Cannot downgrade <plugin> from X to Y" (a plugin checkout older than the PHPUnit DB), reset that plugin's version in the PHPUnit tables (e.g. `docker exec main-db psql -U moodle_user -d main -c "update phpu_config_plugins set value='<lower version>' where plugin='<plugin>' and name='version'"`, using the `phpunit_prefix` from config.php) and re-run `--upgrade`, rather than doing a full `init.php`.

Always look for a running Docker container for the project (e.g. `docker ps`) and run PHPUnit and Behat tests inside it, rather than on the host.

Always run PHP CLI scripts (phpunit, behat, admin/cli/*.php, ad-hoc scripts) inside the Docker container as the web server user (e.g. `docker exec -u www-data ...`), never as root. Root-run CLIs create root-owned files in dataroot/cache that PHP-FPM then cannot delete or overwrite.

When mentioning GitHub issues or pull requests, always use full URLs (e.g. https://github.com/catalyst/moodle-auth_outage/pull/430), never bare #123 numbers, so links never resolve to the wrong repository.

Never run `php public/admin/tool/phpunit/cli/util.php --buildcomponentconfigs`. It litters every plugin repo with untracked `phpunit.xml` and `tests/phpunit.xml` files. Run tests with the root `phpunit.xml` instead, e.g. `vendor/bin/phpunit path/to/tests/foo_test.php`.

Always bump the version number (`version.php`, or `$plugin->version`) by incrementing it by exactly one (the last digit, e.g. 2026051228 -> 2026051229), never jumping to a new date, whenever you add, change or remove a lang string, in any plugin or in core, so the string cache is invalidated and the upgrade runs. Afterwards run the PHPUnit delta upgrade (`util.php --upgrade`).

For plugins (not core), also bump the version by one on any change at all, because our CI requires it. Core only needs a bump for lang string changes.

A PR needs only a single bump relative to its base branch. If the work will be squashed into one commit, bump once for the whole PR and do not bump again on each further edit; if the version has already been bumped in this PR, leave it as is (but still run the delta upgrade if the DB is behind). Only use more than one bump when the PR contains multiple separate changes that will NOT be squashed and that each have their own upgrade step, in which case each such change gets its own bump.

Jira (Moodle tracker): credentials for moodle.atlassian.net are in ~/.netrc, so use `curl -n` against the REST API (e.g. `https://moodle.atlassian.net/rest/api/2/issue/MDL-12345/comment` with a JSON `body`; v2 accepts Jira wiki markup). Never print the contents of ~/.netrc. Never post test steps as a comment: always put them in the "Testing Instructions" field (customfield_10214) with a PUT to the issue.

Whenever you are working on a CLI script (writing, editing, or running one), first look inside ~/scripts for existing scripts and helpers that may already do the job or that you should follow as examples.

Whenever you are working on a Moodle plugin, add an entry to its CHANGELOG.md changelog (rename an existing CHANGES.md with git mv) (create it if missing) following https://common-changelog.org/ : a `## [version] - YYYY-MM-DD` heading per release, with entries grouped under `### Changed`, `### Added`, `### Removed` or `### Fixed`, each a short imperative sentence. Reuse the existing version heading if the PR is already bumped. Also check whether the changelog was updated by the previous change (compare `git log` for CHANGELOG.md against recent commits/version bumps); if earlier changes are missing from it, prompt the user (ask_user) to add the missing entries. Never assume commits share one version: for each commit run `git show <commit>:version.php` from inside the plugin directory (plugins are often their own nested git repos, so use paths relative to the plugin root) and group entries under the version each commit actually set, one heading per version. Use the commit date for each heading, and skip commits whose content you haven't verified rather than guessing.
