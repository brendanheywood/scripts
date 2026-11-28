For Moodle PHPUnit in Docker, after a code or version change run `php public/admin/tool/phpunit/cli/util.php --upgrade` (the delta upgrade) rather than a full `php public/admin/tool/phpunit/cli/init.php`.

Always look for a running Docker container for the project (e.g. `docker ps`) and run PHPUnit and Behat tests inside it, rather than on the host.
