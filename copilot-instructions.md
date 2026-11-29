For Moodle PHPUnit in Docker, after a code or version change run `php public/admin/tool/phpunit/cli/util.php --upgrade` (the delta upgrade) rather than a full `php public/admin/tool/phpunit/cli/init.php`.

Always look for a running Docker container for the project (e.g. `docker ps`) and run PHPUnit and Behat tests inside it, rather than on the host.

Always run PHP CLI scripts (phpunit, behat, admin/cli/*.php, ad-hoc scripts) inside the Docker container as the web server user (e.g. `docker exec -u www-data ...`), never as root. Root-run CLIs create root-owned files in dataroot/cache that PHP-FPM then cannot delete or overwrite.
