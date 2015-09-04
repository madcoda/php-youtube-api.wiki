### Install
Add this package to `composer.json` and run composer update if you haven't already done do.
```bash
composer -vvv update
```
Go to `/config/app.php`, In `providers`, add:
```php

Madcoda\Youtube\YoutubeServiceProviderLaravel5::class,

```
In `aliases`, add:
```php
'Youtube'   => Madcoda\Youtube\Facades\Youtube::class,
```

### Config
In the command line, please run
```shell
php artisan vendor:publish
```
In your `app/config/youtube.php`, you should fill in your api key
```php
<?php

return array(

	/*
	 *  You can set the API Key here
	 */

	'key' => 'ABCDEFGHIJKLMNOPQabcdefghijklmnopq'

);
```