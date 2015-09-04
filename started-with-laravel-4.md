### Install
Add this package to `composer.json` and run composer update if you haven't already done do.
```bash
composer -vvv update
```
Go to `app/config/app.php`, In `providers`, add:
```php

'Madcoda\Youtube\YoutubeServiceProviderLaravel4',

```
In `aliases`, add:
```php
'Youtube' => 'Madcoda\Youtube\Facades\Youtube',
```

### Config
In the command line, please run
```shell
php artisan config:publish madcoda/php-youtube-api
```
In your `app/config/packages/madcoda/php-youtube-api/youtube.php`, you should fill in your api key
```php
<?php

return array(

	/*
	 *  You can set the API Key here
	 */

	'key' => 'ABCDEFGHIJKLMNOPQabcdefghijklmnopq'

);
```