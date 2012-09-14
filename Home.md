Client API for Sales.lv Premium service. In its essence Premium is a platform for implementing services based on mobile-originated (incoming from users) SMS processing. In practice there is a number of applications built upon this platform, for example, user message processing, SMS micropayment handling, lotteries, etc. (Lotteries are a special case as there is a lot of lottery-specific functionality implemented in Premium that goes above and beyond SMS processing).

This is a simple HTTP API where data is requested or manipulated with HTTP requests. We are also providing client libraries (currently only in PHP) to make work easier.

Once you've signed up for the Premium service, you'll be provided with an API key and a campaign code (these will be necessary for making API calls).

[[Making API calls]]
--------------------
This page describes the common information about making any API call

[[Campaign information]]
------------------------
General campaign information

[[Messages]]
------------
Message related operations - retrieving and filtering messages and creating new ones.

[[Statistics]]
--------------
Various statistics and aggregates about the campaign.