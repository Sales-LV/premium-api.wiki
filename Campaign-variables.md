Each campaign has a predefined set of variables for the incoming data. The primary reason is that there must be a fixed message structure to be able to parse SMS messages, for example, if we know that the message has a structure like this: `Keyword FirstName LastName ReceiptNumber` we can parse `Demo Christine Schmitt 817/212` into the correct variables.

The list mentions all of the possible variables, however, most campaigns use only a few of them - it is not necessary to utilize everything.

The names of the variables used in a campaign can be retrieved via [[Info:Get|General campaign information]]. These are the same variable names that can be used for retrieving or creating [[Messages]].

Possible variables are:

### Campaign data
* `Receipt` Receipt number that is being registered.
* `ReceiptUnique` Also a receipt number but in this case a uniqueness constraint is enforced. I.e., you cannot successfully register two identical receipt numbers.
* `Code` Registration code - perhaps a campaign has unique codes for each participant to register, instead of receipt numbers or the like.
* `Date` Any kind of date associated to the campaign or registration, perhaps a purchase date, etc.
* `Store` Store where the purchase associated with the registration was made.
* `Contest` For campaigns where there are, say, multiple contests where answers must be sent, this is the variable where the particular contest is indicated.
* `Answer` Answer to a contest question
* `Prizes` For campaigns where registration to a specific prize is necessary, you can give the prize identifier here. In case of multiple prizes you can submit comma-separated values, e.g., `41282,41287,41288`
* `Language` Language code for the registration

### Personal data
* `FirstName` First name
* `LastName` Last name (if there is no last name or you have only one value for the name, for example, when there is only one form field for name, the name must be submitted as `FirstName`.
* `Age` Age of the person
* `Birthday` Birthday date

### Contact information
* `Phone` Phone number
* `Mail` Email address

### Address
* `City` City
* `Address`  Address
* `Postal` Postal code/ZIP

### Subscription to receive future updates (email newsletters, etc.)
* `Subscribe` General subscribing to news
* `SubscribePhone` To subscribe only the phone number, for example, for SMS updates.
* `SubscribeMail` To subscribe only for email updates

### Social networks
* `Facebook` Link to Facebook profile (or Facebook profile identifier)
* `Twitter` Twitter profile name
* `Draugiem` Link to Draugiem.lv profile (or profile identifier)

In addition, it is possible to define a few custom variables for each campaign in specific cases.