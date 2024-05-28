### Update plugins and themes from wp-admin?

You can, but I recommend to use Composer for this only. But to enable this edit `./src/config/environments/development.php` (for example to use it in Dev)

```shell
Config::define('DISALLOW_FILE_EDIT', false);
Config::define('DISALLOW_FILE_MODS', false);
```

Also take a look at [closed issues](https://github.com/urre/wordpress-nginx-docker-compose/issues?q=is%3Aissue+is%3Aclosed)