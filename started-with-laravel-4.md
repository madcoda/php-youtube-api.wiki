## Getting started with Laravel 4 project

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

### Test it out
To Verify it's working, feel free to create a controller and map to a route, here is a simple controller example

routes.php
```php
Route::get('/', 'YoutubeController@index');
```
YoutubeController.php
```php
class YoutubeController extends BaseController {

    public function index()
    {
        dd(Youtube::getVideoInfo(Input::get('vid', 'dQw4w9WgXcQ')));
    }

}
```