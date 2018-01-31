The ErrorApi uses PHPUnit for unit and integration testing.

To ensure that your current ErrorApi is working follow these steps:

```shell
$ vagrant ssh
$ cd /var/www/error_api
$ sudo phpunit -c build/phpunit.xml
```