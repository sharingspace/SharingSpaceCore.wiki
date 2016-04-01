We use [PHPDocumentor-style docblocks](https://phpdoc.org/docs/latest/index.html) and PSR-2 coding standards wherever possible. 

To check for compliance, you can use  [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) by Squiz.

To set PSR-2 as the default coding standard, use:

```
phpcs --config-set default_standard PSR2
```


If you want to use `phpcbf` to automatically fix issues with coding standards, use:

```
phpcbf app/Http --no-patch
phpcbf app/Models --no-patch
```