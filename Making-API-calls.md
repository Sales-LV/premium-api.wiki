Each API call is a HTTP request, either GET for most data retrieval requests or POST for anything that can write/change any data.

The structure of the request is that the URL will contain everything needed to determine the operation you want to make or data to retrieve, and the request body will contain any parameters necessary (if applicable). I.e., every operation (message retrieval, statistics, campaign information retrieval) will have it's own URL.

The URL also contains your API key and the API version you want to use. The API key will be provided to you but the API version is the same for everyone. Currently, the latest version (and the version specified in examples) is 1.0. The version number is included in the request to maintain compatibility, should any backwards-incompatible changes be introduced into the API.

The basic URL structure is:

    https://premium.sales.lv/API:[VERSION](:[FORMAT])/Key:[KEY]/Code:[CAMPAIGN CODE]/[SECTION]:[OPERATION]

* _VERSION_ is API version number to maintain compatibility when changes to the API are made. If not specified, it defaults to the latest version (currently 1.0). (Note: changes to the API may be made without increasing the version number, if those changes don't break compatibility).
* _FORMAT_ is data exchange format. Currently we support JSON and XML. To indicate a particular data format, you should put "json" or "xml" here. This part can also be omitted and the API will default to JSON.
* _KEY_ is your API key, we'll use `1234567890abcdef` in the examples but obviously it isn't a real key.
* _CAMPAIGN CODE_ is your campaign code, that too will be provided to you. We'll use `demo` in our examples.
* _SECTION_ is the general part of the data you want to operate on, for example, `Messages` for SMS messages, `Info` for general information, `Statistics` for campaign statistics, etc.
* _OPERATION_ is the name of the command you're issuing (for example, `Get` or `Add` - it depends on the section). Detailed descriptions are given in the relevant sections' pages.

So, an example request URL could be:

    https://premium.sales.lv/API:1.0:json/Key:1234567890abcdef/Code:demo/Info:Get

or

    https://premium.sales.lv/API:1.0:xml/Key:1234567890abcdef/Code:demo/Info:Get

The response to any correct API request should be a JSON-encoded object or XML content. If you're using JSON, the easiest way to operate with that is to parse it into an associative array. If you're using XML, the response content will always be included in a toplevel tag named *Premium*.

For example, if an API request like the one above will have an incorrect API key, this is what will be returned:

    {"ErrNo":1,"Error":"'API Key \"1234567890abcdef\" not authorized for IP address \"127.0.0.1\" and campaign \"demo\""}

or

    <?xml version="1.0" encoding="utf-8"?>
    <Premium>
        <ErrNo>1</ErrNo>
        <Error><![CDATA[API Key "1234567890abcdef" not authorized for IP address "127.0.0.1" and campaign "demo"]]></Error>
    </Premium>

### [[Request errors|Error codes]]

The resulting data will differ for any successful request, however, unsuccessful requests will contain and element with the key of `ErrNo` containing error number and `Error` with a textual description. Error codes are listed [[here|Error codes]]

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