## Getting started with plain PHP project (with composer)
### Install
Add this package to `composer.json` and run composer update if you haven't already done do.
```bash
composer -vvv update
```
### Initialize
```php
require 'vendor/autoload.php';

use Madcoda\Youtube;

$youtube = new Youtube(array('key' => '/* Your API key here */'));
```
### Try it out
```php
// Return a std PHP object 
$video = $youtube->getVideoInfo('rie-hPVJ7Sw');
print_r($video);
```