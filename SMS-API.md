This service is usually used to implement charging for some service via SMS. The SMS messages are called *Premium* messages because they can be charged at various rates between 0 and EUR 4.27 (incl. VAT). However, it is also possible to process SMS messages that don’t cost anything to the user or the price is the minimum allowed by the operator, e.g., EUR 0.05, to cover the service costs.

## How does SMS processing work?
The usual process is this:

1. User sends a SMS message from their phone.
2. Operator receives the message and passes it on to us and we do the preliminary
processing of the message.
3. Depending upon the short code used and the keyword in the beginning of the message,
we determine to whom it belongs.
4. Next, the message is passed on to your application according to this specification.
5. Your system, upon receiving the message, must respond with the response SMS text and
the price that we should charge to the end user.
6. We pass on this information further to the operator. The operator then attempts to
charge the user’s account and send them the response message (if the account cannot be charged, the user does not receive the response message.) Unless the messages are free of charge to the end user, the response message is mandatory.
7. Afterwards the operator gives us the charging status information about the message which we then pass on to your application.

Processing of incoming SMS messages is possible for LMT (incl. Amigo clients), Tele2 and Bite users, including users of prepaid cards from these operators (ZZ, O-Karte, etc.).  
It is possible to provide this service to Lithuanian and Estonian mobile phone users as well.

## Specific details that should be taken into account

To avoid confusion arising from nuances how operators are processing these messages, you should know:
* As of fall 2010 Tele2 started to exert more control on premium-priced SMS services (mostly on subscription services) and other operators followed soon after. Because of that the operators must be notified about new services that are being provided, i.e., they must be notified about service short code, keyword in the SMS message as well as contact information and where more detailed description can be found. This information actually serves a valuable purpose as that is what the operators’ front line staff can use to handle user complaints and if all information is current, it is very rare that an issue is raised further from the operator. A table that must be filled with this data is added to our agreement as an appendix.
* Because of laws and regulations, in case the end user is charged of the SMS message, for some countries the price of the message must be specified in the message itself, for the benefit of the consumer. This effectively shortens the available response text to 119 characters, instead of the standard 160 characters. This rule does not apply to free-of-charge messages.

## Necessary steps before using this service:

To begin using the service we must sign an agreement and you must inform us about:

1. HTTP address to use to give you incoming SMS messages, e.g., http://www.example.com/sms.php;
2. HTTP address to use to give you charging status messages, e.g., http:// www.example.com/sms_status.php.
3. Information about the SMS service as required in the appendix to the agreement

## Incoming SMS processing

Upon receiving a message, we make a HTTP POST request to the address you have specified with these parameters:
* `Phone`: phone number
* `Operator`: [[Mobile operator code|Mobile operator codes]]
* `Message`: Full content of the received message
* `ID`: SMS identifier. This number will also be used when charging status information will be passed to you. It can also be used later to retrieve information about the message via the [other parts of this API](https://github.com/Sales-LV/premium-api/wiki/Messages).

## Response text and charge amount
Upon receiving the above HTTP POST request your application must respond with response text and the amount the user should be charged for. Response text should be simply output in response body and the charge amount should be set as an HTTP header called `X-Premium-Price`. Charge amount should be specified in cents, e.g., for a EUR 0.35 charge the amount should be 35 but for a EUR 2.50 charge it should be 250.
￼￼￼￼
### PHP code example
    <?php
    print_r($_POST);
    /*
        Array
        (
            [Phone] => 3712XXXXXXX
            [Operator] => L
            [Message] => Hello, world
            [ID] => 123456
        )
    */

    // ... after SMS processing ...
    header('X-Premium-Price: 35');
    echo 'Thank you, your message has been received!';

The response message is mandatory if you wish to charge anything for it to the end user (i.e., the charge amount is not 0.) Possible amounts to charge are: 0, 5, 10, 15, 20, 25, 30, 35, 45, 50, 60, 75, 95, 100, 125, 150, 200, 250, 300. In case the amount is not specified or the value is not one of the above, it is assumed to be 0.
Response text must contain only characters specified in the [standard GSM alphabet](http://en.wikipedia.org/wiki/GSM_03.38). In case your application outputs other symbols, they will be substituted to the closest possible characters in the GSM alphabet, e.g., Ā => A, ž => z, э => e, и => i, etc. Other symbols that cannot be transposed will be omitted. Also, as the length of a standard one-part SMS is 160 characters, the remaining text will be cut off if it is too long. Due to local regulations in some countries message text must contain a notice about message price, which will effectively shorten the available response message length.

You can leave the response text empty if you don't need to respond to the message immediately or if you plan on responding otherwise, for example, via email. However, in such case you will not be able to charge the user for any kind of money.

It is also possible to specify binary content for the SMS message. In this case it must be output hex-encoded and the maximum length is 140 bytes (280 hex digits). To indicate that the content is binary, you must set another HTTP header called `X-Premium-Binary` that must be set to 1 (the digit one, to indicate “True”).

If no response (as in a request timeout, not just empty response body) will be received from you or the response will be incorrect, the same request will be made up to 10 times, with the time interval increasing by 5 minutes each time – first, 5 minutes, then 10, then 15, 25, 30, 35, 40, 45 and 50 minutes. After that no more requests will be made for this message.

## SMS charging
After the response text has been sent to the user and the operator has attempted to charge the user’s account we receive the status information. The address you have specified to pass this information to will receive an HTTP POST request with these parameters:

* `ID`: SMS identifier that was specified in the original request (see above)
* `Status`: [[SMS charge status|SMS charging status]]  

### PHP code example
    <?php
    print_r($_POST);
    /*
        Array
        (
            [ID] => 123456
            [Status] => Delivered
        )
    */

    //.. Do what's necessary with $_POST['ID'] and $_POST['Status']

## Additional information

Besides the SMS data exchange between our applications you can also access our application where you can log in and see an overview about all of the received SMS messages as well as detailed reports about each and every one SMS received. The same data can also be retrieved [with this API](https://github.com/Sales-LV/premium-api/wiki/Messages).