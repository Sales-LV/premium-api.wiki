See [[Making API calls]] about making requests to the API.

Messages are the lifeblood of the Premium service. Every incoming SMS message or registration from a website (coming in through this very same API) is stored as a Message in Premium. Currently there are three kinds of messages:

**SMS** - these messages are sent from users' mobile phones as SMS and they have more data than others - message tariff, whether the user was charged for it, what he was charged, raw incoming SMS text, the response that the user received, etc.  
**API** - these are messages submitted via API from any external system or website.  
**OPER** - these messages do not much differ from API messages but they were submitted manually by call center  operators.

Normally most campaigns only use SMS and/or API messages.

The section name for API requests is `Messages` and there are currently two operations available:

## Get

**Get** retrieves a single message by its identifier

Example URL: `https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:Get/ID:1234`  
HTTP method: `GET`  
Required parameters:  
* `int ID` Message identifier in the URL

Returns an associative array with campaign data:
* `int ID` Message ID
* `string Time` Time when message was received (ISO 8601 formatted datetime)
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
    * `string Status` Message status, i.e., charged, response sent, etc. Listed below
* Also the campaign variables are added on to this array. (The same variables that can be retrieved with [[Info:Get|General campaign information]]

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

## List

**List** returns a list of messages

Example URL: `https://premium.sales.lv/API:1.0/Key:1234567890abcdef/Code:demo/Messages:List`  
HTTP method: `POST`  
Required parameters:
* `array Filter1` Filtering parameters, JSON-encoded
* `array Filter2` Filtering parameters, JSON-encoded, optional
* `int Offset`, optional