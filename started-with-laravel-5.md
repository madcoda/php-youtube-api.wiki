## Getting started with Laravel 5 project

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
In your `/config/youtube.php`, you should fill in your api key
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

In `app/Http/routes.php`
```php
Route::get('/', 'YoutubeController@index');
```
In `app/Http/Controllers/YoutubeController.php`
```php
namespace App\Http\Controllers;

class YoutubeController extends Controller {

    public function index()
    {
        dd(Youtube::getVideoInfo(Input::get('vid', 'dQw4w9WgXcQ')));
    }

}
```