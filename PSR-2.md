To set PSR-2 as the default coding standard, use:

```
phpcs --config-set default_standard PSR2
```


If you want to use `phpcbf` to automatically fix issues with coding standards, use:

```
phpcbf app/Http --no-patch
phpcbf app/Models --no-patch
```

