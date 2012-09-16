Each API call is a HTTP request, either GET for most data retrieval requests or POST for anything that can write/change any data.

The structure of the request is that the URL will contain everything needed to determine the operation you want to make or data to retrieve, and the request body will contain any parameters necessary (if applicable). I.e., every operation (message retrieval, statistics, campaign information retrieval) will have it's own URL.

The URL also contains your API key and the API version you want to use. The API key will be provided to you but the API version is the same for everyone. Currently, the latest version (and the version specified in examples) is 1.0. The version number is included in the request to maintain compatibility, should any backwards-incompatible changes be introduced into the API.

The basic URL structure is:

    https://premium.sales.lv/API:[VERSION]/Key:[KEY]/Code:[CAMPAIGN CODE]/[SECTION]:[OPERATION]

* _VERSION_ is always 1.0 for everything described here.
* _KEY_ is your API key, we'll use `1234567890abcdef` in the examples but obviously it isn't a real key.
* _CAMPAIGN CODE_ is your campaign code, that too will be provided to you. We'll use `demo` in our examples.
* _SECTION_ is the general part of the data you want to operate on, for example, `Messages` for SMS messages, `Info` for general information, `Statistics` for campaign statistics, etc.
* _OPERATION_ is the name of the command you're issuing (for example, `Get` or `Add` - it depends on the section). Detailed descriptions are given in the relevant sections' pages.

So, an example request URL could be:

    https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Info:Get

The response to any correct API request should be a JSON-encoded object. The easiest way to operate with that is to parse it into an associative array.

The resulting data will differ for any successful request, however, unsuccessful requests will contain and element with the key of `ErrNo` containing error number and `Error` with a textual description.

For example, if an API request like the one above will have an incorrect API key, this is what will be returned:

    {"ErrNo":1,"Error":"'API Key \"1234567890abcdef\" not authorized for IP address \"127.0.0.1\" and campaign \"demo\""}

### Possible error codes:

These are common error codes that could be returned for any API call. Some other operation-specific errors might be encountered too but those are described in their respective pages.

* 0 - ERROR_NONE: Successful API call, no error encountered
* 1 - ERROR_UNAUTHORIZED: Either the API key was not recognized or this API key is not allowed with the specified campaign code or IP address you're using
* 2 - ERROR_INVALID_RESPONSE: An invalid response was received from Premium. Check if the API call was correct and the HTTP request was well-formed.
* 3 - ERROR_EMPTY_RESPONSE: An empty response was received from Premium. Check the same as above.
* 4 - ERROR_EMPTY_REQUEST: An empty request was received by Premium. Most likely your HTTP request wasn't well-formed.
* 5 - ERROR_UNKNOWN_COMMAND: You've specified an unknown section or operation in the URL
* 7 - ERROR_REQUEST: Couldn't make request to Premium. Most likely due to problems with internet connection or Premium system is down
* 8 - ERROR_CANNOT_MAKE_HTTP_REQUEST: This error is specific to our libraries to indicate that your system does not have any means to make a HTTP request that are necessary for it to work.

In addition to these error codes, the HTTP status code will indicate an error as well, for example, `401` for unauthorized requests, `404` when no data was found, etc.

### PHP example

    $API = new PremiumAPI('1234567890abcdef', 'demo');
    $Info = $API -> Info_Get();
    if ($API -> ErrNo)
    {
        // Request failed
        echo 'Error #'.$API -> ErrNo.': '.$API -> Error;
    }
    else
    {
        // Request successful
        print_r($Info);
    }

### About date and time values

Everywhere where dates and times figure in this API, it is recommended to use [ISO 8601 date and time formats](http://en.wikipedia.org/wiki/ISO_8601), e.g., `YYYY-MM-DD` and the like. We do try to parse different date and time formats but with other formats some values might be too ambiguous.  
In every place where dates and times are returned from Premium, they are ISO-8601-formatted.