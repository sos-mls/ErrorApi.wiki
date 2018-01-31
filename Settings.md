The email responses related to [error creation](API-Create) depends on the current settings in the `src/protected/config/params.php` file. The default settings for how often the error API sends an email is stored in the `minimum_eternal_email_execution_time` key. The maximum amount of characters in the `information` of the error are stored in the `max_error_email_length` key.

The emailing Library utilizes [SendGrid](https://sendgrid.com/). The [SendGrid-LightWeight-PHP-API](https://github.com/fufu70/SendGrid-LightWeight-PHP-API) is the SendGrid library utilized. The `send_grid` key contains all the information necessary to send emails. To create email templates refer to the SendGrid [Transactional Template](https://sendgrid.com/docs/User_Guide/Transactional_Templates/index.html) Overview or copy and paste an [exmaple template](https://github.com/fufu70/SendGrid-LightWeight-PHP-API/blob/master/common/template-example.html) from the [SendGrid-LightWeight-PHP-API](https://github.com/fufu70/SendGrid-LightWeight-PHP-API).

It is recommended to set the `username`, `password`, and `key` for SendGrid as Server environment variables. To set $_SERVER variables with apache please refer to Apache's [SetEnv](http://httpd.apache.org/docs/2.2/mod/mod_env.html#setenv).


```php
<?php
...
    // one hour
    'minimum_eternal_email_execution_time' => 3600,

    // we don't want to have an email error text larger than 100 characters
    'max_error_email_length' => 100,

    'send_grid' => [
        'username'    => 'My_SendGrid_Username',
        'password'    => 'My_SendGrid_Password',
        'template_id' => 'My_SendGrid_TemplateId',
        'name'        => 'My_SendGrid_Name',
        'key'         => 'My_SendGrid_Key'
    ]
...
```