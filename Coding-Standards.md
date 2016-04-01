We use [PHPDocumentor-style docblocks](https://phpdoc.org/docs/latest/index.html) and PSR-2 coding standards wherever possible. Please set your code editor to use 4-spaces in place of tabs.

To check for compliance, you can use  [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) by Squizlabs.

To set PSR-2 as the default coding standard, use:

```
phpcs --config-set default_standard PSR2
```

If you want to use `phpcbf` to automatically fix issues with coding standards, use:

```
phpcbf app/Http --no-patch
phpcbf app/Models --no-patch
```