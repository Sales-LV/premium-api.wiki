PHP client library can be found in `lib/php/premium-api.php` [here](https://github.com/Sales-LV/premium-api). A limited usage example is provided in `lib/php/example.php`.

## Requirements:
* [PHP 5.2 or newer](http://www.php.net/)
* One of these:
    * [pecl_http](http://pecl.php.net/package/pecl_http) extension is recommended but not mandatory.
    * enabled [cURL library](http://www.php.net/manual/en/book.curl.php).
    * [allow_url_fopen](http://php.net/manual/en/filesystem.configuration.php) set to true.

## Library usage

First, of course, the library files must be included in your code, for example:

    require('lib/php/premium-api.php');

An API object must be created (the API key and campaign code you've been given must be passed as parameters to the constructor:

    // "1234567890abcdef" is the API key and "demo" is the campaign code
    $Premium = new PremiumAPI('1234567890abcdef', 'demo')

After all that you can use the object's methods to retrieve data from Premium:

### [[General campaign information]]
* `array Info_Get()` Retrieves an array with general campaign information, no parameters required.

### [[Messages]]
* `array Messages_Get(int ID)` Retrieves a single message by ID. The structure is described in the [[Messages]] page.
* `array Messages_List(array Filter1, [array Filter2 = null, [int Offset = 0]])` Retrieves a number of messages filtered by the given parameters at the given offset of the list

### [[Statistics]]
* `array Statistics_General()` Retrieves general campaign statistics and aggregate data