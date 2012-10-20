See [[Making API calls]] about making requests to the API.

This section has only one operation:

## Info:Get

**Get** retrieves general data about the campaign itself.

Example URL: `https://premium.sales.lv/API:1.0:json/Key:1234567890abcdef/Code:demo/Info:Get` or `https://premium.sales.lv/API:1.0:xml/Key:1234567890abcdef/Code:demo/Info:Get`  
HTTP method: `GET`  
No parameters required.

Returns an associative array with campaign data:
* `string Title` Campaign title
* `int ID` Campaign ID
* `string Code` Campaign code (for example, for API requests)
* `string StartTime` Start time (ISO 8601 formatted datetime) or boolean false, if specific start time is not defined
* `string EndTime` End time (ISO 8601 formatted date) or boolean false, if specific end time is not defined
* `bool Archive` True/1 indicates that the campaign is archived and inactive
* `array Variables` List of variables accepted for this campaign (When a campaign is created, it has a fixed SMS structure to facilitate automated parsing, for example, a SMS message to register for a lottery commonly contains first and last names, and a receipt number. In that case the incoming message would look something like `Demo Christine Schmitt 321/987`.). The same variable names must be used to create and submit new messages via API. [[List of possible campaign variables|Campaign variables]]
* `array SMS` Associative array with SMS parameters if SMS is enabled for this campaign
    * `string Keyword` SMS keyword (that should be prefixed to the SMS message to recognize as sent to this campaign
    * `int ShortCode` Short code (number for SMS sending, e.g. 1838)
    * `string Country` Two-letter country code where the short code is operational (e.g., LV for Latvia, UK for United Kingdom, etc.)
    * `array Response` List of responses to incoming SMS messages:
        * `Before` Before the campaign start time
        * `During` Between start and end times
        * `After` After the campaign end time
        * `Error` Response to incorrect messages

        Each of these responses is an associative array with this structure:

        * `int Tariff` Message price (in smallest units, e.g., Euro cents or Latvian santims)
        * `string Currency` Currency code, e.g., USD, EUR, LVL, etc.
        * `string Message` Message text that shall be sent back to the user as a response

#### Notes:

* Due to local regulations, if the user will be charged for the SMS message, a notification about message price may be prepended or appended to the response text. This part of the text is added automatically and does not appear in the response texts given here.

### XML example

Request:

    URL: https://premium.sales.lv/API:1.0:xml/Key:1234567890abcdef/Code:demo/Info:Get

Response:

    <?xml version="1.0" encoding="utf-8"?>
    <Premium>
        <Title><![CDATA[Demo lottery]]></Title>
        <ID>223</ID>
        <Code><![CDATA[demo]]></Code>
        <StartTime><![CDATA[2012-02-02T00:00:00+02:00]]></StartTime>
        <EndTime><![CDATA[2012-03-20T00:00:00+02:00]]></EndTime>
        <Archive></Archive>
        <SMS>
            <Keyword><![CDATA[demo]]></Keyword>
            <ShortCode>1838</ShortCode>
            <Country><![CDATA[LV]]></Country>
            <Response>
                <Before>
                    <Tariff>0</Tariff>
                    <Currency><![CDATA[LVL]]></Currency>
                    <Text><![CDATA[Campaign has not yet started, please try later]]></Text>
                </Before>
                <During>
                    <Tariff>0</Tariff>
                    <Currency><![CDATA[LVL]]></Currency>
                    <Text><![CDATA[Thank you for registering!]]></Text>
                </During>
                <After>
                    <Tariff>0</Tariff>
                    <Currency><![CDATA[LVL]]></Currency>
                    <Text><![CDATA[Sorry, the campaign is already over. Better luck next time!]]></Text>
                </After>
                <Error>
                    <Tariff>0</Tariff>
                    <Currency><![CDATA[LVL]]></Currency>
                    <Text><![CDATA[Message incorrect, it should be "Demo First name Last name Receipt number"]]></Text>
                </Error>
            </Response>
        </SMS>
        <Variables>
            <Variable><![CDATA[Phone]]></Variable>
            <Variable><![CDATA[FirstName]]></Variable>
            <Variable><![CDATA[LastName]]></Variable>
            <Variable><![CDATA[ReceiptUnique]]></Variable>
            <Variable><![CDATA[IP]]></Variable>
        </Variables>
    </Premium>

### PHP example

    $API = new PremiumAPI('1234567890abcdef', 'demo');
    $Info = $API -> Info_Get();
    print_r($Info);

Outputs:

    Array
    (
        [Title] => Demo lottery
        [ID] => 223
        [Code] => demo
        [StartTime] => 2012-02-02T00:00:00+02:00
        [EndTime] => 2012-03-20T00:00:00+02:00
        [Archive] => 0
        [SMS] => Array
        (
            [Keyword] => demo
            [ShortCode] => 1838
            [Country] => LV
            [Response] => Array
            (
                [Before] => Array
                (
                    [Tariff] => 0
                    [Currency] => LVL
                    [Text] => Campaign has not yet started, please try later
                )
                [During] => Array
                (
                    [Tariff] => 0
                    [Currency] => LVL
                    [Text] => Thank you for registering!
                )
                [After] => Array
                (
                    [Tariff] => 0
                    [Currency] => LVL
                    [Text] => Sorry, the campaign is already over. Better luck next time!
                )
                [Error] => Array
                (
                    [Tariff] => 0
                    [Currency] => LVL
                    [Text] => Message incorrect, it should be "Demo First name Last name Receipt number"
                )
            )
        )
        [Variables] => Array
        (
            [0] => Phone
            [1] => FirstName
            [2] => LastName
            [3] => ReceiptUnique
            [4] => IP
        )
    )