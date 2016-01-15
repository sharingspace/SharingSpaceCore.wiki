We use the [Codeception](http://codeception.com) package to facilitate easy Acceptance testing and Unit testing. Codeception uses PHPUnit, but also provides BDD test functionality. We have very poor code coverage right now because startup and also because reasons, but we're working on that.

The first time you want to run Codeception, you have to create your sqlite database and run migrations:

```
touch /path/to/the/app/database/database.sqlite
php artisan migrate --database=sqlite --force
```

If you need to reset your test database for any reason, run:

```
rm /path/to/the/app/database/database.sqlite
touch /path/to/the/app/database/database.sqlite
php artisan migrate --database=sqlite --force
```


All of the tests can be found in the `tests` directory (as opposed to Laravel's default 'app/tests` directory). To run the test suite, cd to the project root and run:

	./vendor/bin/codecept run

PHPUnit tests should be placed in `tests/unit`, functional tests should be placed in `tests/functional` and acceptance tests should be placed in `tests/acceptance`.

To generate a readable script of acceptance tests (which will be placed in the `tests/_data/scenarios/acceptance` directory, run:

	./vendor/bin/codecept g:scenarios acceptance --format html

Alternatively if you want them all in one file, you can run:

	./vendor/bin/codecept g:scenarios acceptance --format html --single-file

To run code coverage tests (which will totally bum you out so I don't recommend it), you must have xdebug installed and configured for your PHP cli, and then run:

    ./vendor/bin/codecept run --coverage --coverage-xml --coverage-html