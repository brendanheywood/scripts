For Moodle PHPUnit in Docker, after a code or version change run `php public/admin/tool/phpunit/cli/util.php --upgrade` (the delta upgrade) rather than a full `php public/admin/tool/phpunit/cli/init.php`.

Always look for a running Docker container for the project (e.g. `docker ps`) and run PHPUnit and Behat tests inside it, rather than on the host.

Always run PHP CLI scripts (phpunit, behat, admin/cli/*.php, ad-hoc scripts) inside the Docker container as the web server user (e.g. `docker exec -u www-data ...`), never as root. Root-run CLIs create root-owned files in dataroot/cache that PHP-FPM then cannot delete or overwrite.

When mentioning GitHub issues or pull requests, always use full URLs (e.g. https://github.com/catalyst/moodle-auth_outage/pull/430), never bare #123 numbers, so links never resolve to the wrong repository.

Never run `php public/admin/tool/phpunit/cli/util.php --buildcomponentconfigs`. It litters every plugin repo with untracked `phpunit.xml` and `tests/phpunit.xml` files. Run tests with the root `phpunit.xml` instead, e.g. `vendor/bin/phpunit path/to/tests/foo_test.php`.

Always bump the version number (`version.php`, or `$plugin->version`) by incrementing it by exactly one (the last digit, e.g. 2026051228 -> 2026051229), never jumping to a new date, whenever you add, change or remove a lang string, in any plugin or in core, so the string cache is invalidated and the upgrade runs. Afterwards run the PHPUnit delta upgrade (`util.php --upgrade`).

For plugins (not core), also always bump the version by one on any change at all, because our CI requires it. Core only needs a bump for lang string changes.

Jira (Moodle tracker): credentials for moodle.atlassian.net are in ~/.netrc, so use `curl -n` against the REST API (e.g. `https://moodle.atlassian.net/rest/api/2/issue/MDL-12345/comment` with a JSON `body`; v2 accepts Jira wiki markup). Never print the contents of ~/.netrc. Never post test steps as a comment: always put them in the "Testing Instructions" field (customfield_10214) with a PUT to the issue.
