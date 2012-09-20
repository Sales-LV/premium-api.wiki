See [[Making API calls]] about making requests to the API.

Messages are the lifeblood of the Premium service. Every incoming SMS message or registration from a website (coming in through this very same API) is stored as a Message in Premium. Currently there are three kinds of messages:

* SMS messages (`SMS`) - these messages are sent from users' mobile phones as SMS and they have more data than others - message tariff, whether the user was charged for it, what he was charged, raw incoming SMS text, the response that the user received, etc.  
* Messages submitted via API (`API`) - these are messages submitted via API from any external system or website.  
* Messages entered by call center operators (`OPER`) - these messages do not much differ from API messages but they were submitted manually by call center  operators.

The code in parentheses is the message type as returned by `Messages:Get` or `Messages:List`, or any other operation for that matter.

Normally most campaigns only use SMS and/or API messages.

There are currently three operations available:

## Messages:Create

This message can be used to submit a new message to Premium

Example URL: `https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:Create`  
HTTP method: `POST`  
Required parameters:  
* `string` Any of the [[campaign variables|Campaign variables]] defined for this campaign
* `string IP` end user IP address
* `string Phone` Phone number submitted with the data. (Normally participants are recognized by their phone numbers but in specific cases another variable can be used for that)

Returns an associative array with data about the message
* `int ID` Message identifier

In addition to the ID, you should check the [[error code|Error codes]] and error message because even messages with errors are saved unless it's impossible. For example, the error code could indicate that the message was submitted after the campaign has ended but the message is still saved and visible in the Premium application but it is marked as having an error.
See the [[error code|Error codes]] page for possible error values.

### PHP example

    $API = new PremiumAPI('1234567890abcdef', 'demo');
    $Message = $API -> Messages_Create(array(
        'FirstName' => 'George',
        'LastName' => 'Brown',
        'ReceiptUnique' => '321/654',
        'Phone' => '37121234567'
    ));
    print_r($Message);

Outputs:

    Array
    (
        [ID] => 8910292
        [ErrNo] => 13
        [Error] => Campaign has not yet started, please try later.
    )

## Messages:Get

**Get** retrieves a single message by its identifier

Example URL: `https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:Get/ID:1234`  
HTTP method: `GET`  
Required parameters:  
* `int ID` Message identifier in the URL

Returns an associative array with campaign data:
* `int ID` Message ID
* `string Time` Time when message was received (ISO 8601 formatted datetime)
* `string Reference` Reference identifier that was submitted through the API along with the message (for example, you could save the message on your side, then submit it to us via the API and add this identifier. That way you can later retrieve message data from us with the same identifier that you used in your system)
* `string Phone` Phone number associated with the message (the number that a SMS was sent from or the number that was submitted from a website alongside other data)
* `string Type` Message type, one of SMS, API or OPER (see above)
* `bool Error` Indicates if there was any error with the message
* `string ErrorCode` Error code (one of the ones listed below)
* `array SMS` If the message is a SMS, this is an associative array, otherwise it is boolean false:
    * `string Incoming` Raw incoming message text
    * `string Outgoing` Raw outgoing message text
    * `string Operator` [[Mobile operator code|Mobile operator codes]]
    * `int Charge` What the user was charged for (in smaller units, e.g., euro cents or Latvian santims)
    * `string Currency` Currency code for the charged amount
    * `string Status` [[Message status, i.e., charged, response sent, etc.|SMS charging status]]
* Also the campaign variables are added on to this array. (The same variables that can be retrieved with [[Info:Get|General campaign information]]). More on campaign variables can be found [[here|Campaign variables]].

### PHP example

    $API = new PremiumAPI('1234567890abcdef', 'demo');
    $Message = $API -> Messages_Get(98765432);
    print_r($Message);

Outputs:

    Array
    (
        [ID] => 98765432
        [Time] => 2012-02-04T20:52:17+02:00
        [Phone] => 37121234567
        [Type] => SMS
        [Error] => 0
        [ErrorType] => 
        [SMS] => Array
        (
            [Incoming] => Demo Christine Schmitt 321/987
            [Outgoing] => Thank you for registering!
            [Operator] => L
            [Charge] => 0
            [Currency] => LVL
            [Status] => Charged
        )
        [FirstName] => Christine
        [LastName] => Schmitt
        [ReceiptUnique] => 321/987
    )

## Messages:List

**List** returns a list of messages

Example URL: `https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:List`  
HTTP method: `POST`  
Required parameters:
* `array Filter1` Filtering parameters, JSON-encoded
* `array Filter2` Filtering parameters, JSON-encoded, optional
* `int Offset`, optional

The two arrays are what's used for filtering messages. A number of parameters, listed below, can be set here to filter messages by. The array keys should be parameter names and values should be the respective values to filter by. The parameters that can be given are:
* `int ID` Message ID
* `string Phone` Phone number associated with the message
* `string Time` Time when message was submitted. An attempt is made to parse various date and time formats, however, to avoid any ambiguity, ISO 8601 formatted datetime is recommended (`YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS+TZ`, e.g., *2012-10-18* or *2012-12-21T13:41:59+02:00*)
* `bool Error` To indicate filtering by message errors. If True/1, only erroneous messages are returned, if False/0, only correct messages are returned. If not given, all messages are returned.
* `string Operator` [[Mobile operator code|Mobile operator codes]]
* `string Reference` Reference identifier for API-submitted messages (see Messages:Add about setting the reference ID).
* `string` Any other campaign variables (see [[Info:Get|General campaign information]] for a more detailed explanation). More on campaign variables can be found [[here|Campaign variables]].

If you need to retrieve multiple messages with different values to filter by, you can use an array of values, for example:

    URL: https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:List
    Method: POST
    Request body: Filter1={"ID":[123,124,129]}
    The resulting response will contain messages with the IDs 123, 124 and 129.

*URL-encoding of values is not done intentionally, otherwise the example would be unreadable. In real life, however, it would make the request invalid.*

The reason for the second array is to allow filtering messages by value ranges - the value with the same name should be present in both arrays, one should be the lowest value, other should be the highest value. For example:

    URL: https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:List
    Method: POST
    Request body: Filter1={"ID":[123]}&Filter2={"ID":[319]}
    The resulting response will contain messages with the IDs between 123 and 319.

For performance reasons the returned message lists are limited to up to 1000 messages, hence the `Offset` parameter. If, for example, you have 9000 messages in your campaign, you can first make a request without specifying `Offset` or setting it to 0. For the next request you should set it to 1000, then 2000, etc. until no data is returned or the amount of returned messages is lower than 1000.

The returned data is an array containing messages in the structure that is described above in Messages:Get.


### PHP example
#### Retrieving a list of messages with specific identifiers
    $API = new PremiumAPI('1234567890abcdef', 'demo');
    $Messages = $API -> Messages_List(array(
        'Reference' => array(123, 124, 129)
    ));
    print_r($Messages);

Outputs:

    Array
    (
        0 => Array
        (
            [ID] => 9918178
            [Reference] => 123
            ...
        )
        1 => Array
        (
            [ID] => 9918183
            [Reference] => 124
            ...
        )
        2 => Array
        (
            [ID] => 9918192
            [Reference] => 129
            ...
        )
    )

The output content is contracted for readability but the real array structure will be the same as in Messages:Get above.

#### Retrieving a list of messages submitted within a given amount of time
    $API = new PremiumAPI('1234567890abcdef', 'demo');
    $Messages = $API -> Messages_List(array(
        'Time' => '2012-10-14'
    ),
    array
    (
        'Time' => '2012-10-16'
    ));
    print_r($Messages);

Outputs:

    Array
    (
        [0] => Array
        (
            [ID] => 9918178
            [Time] => 2012-10-14T11:46:04+03:00
            ...
        )
        [1] => Array
        (
            [ID] => 9918179
            [Time] => 2012-10-14T19:02:55+03:00
            ...
        )
        [2] => Array
        (
            [ID] => 9918182
            [Time] => 2012-10-15T09:16:09+03:00
            ...
        )
        [3] => Array
        (
            [ID] => 9918195
            [Time] => 2012-10-15T23:12:46+03:00
            ...
        )
    )

The output content is contracted for readability but the real array structure will be the same as in Messages:Get above.