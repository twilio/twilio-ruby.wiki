The twilio-ruby library is divided into multiple parts:

## [REST](REST)

  Make phone calls, send text messages, and communicate with any part of the [Twilio REST API][rest-api].

## [TwiML](twiml)

  Construct [TwiML][twiml] responses when Twilio makes a request to your server.

## [Security][request-validator]

  Validate that requests to your Twilio webhooks are actually coming from Twilio. 

## [JWT][:tokens]

  Construct Twilio Client Capability Tokens, Access Tokens, and TaskRouter tokens! 

[rest-api]: http://www.twilio.com/docs/api/rest
[twiml]: http://www.twilio.com/docs/api/twiml
[request-validator]: https://github.com/twilio/twilio-ruby/wiki/Request-Validator
[tokens]: https://github.com/twilio/twilio-ruby/wiki/JWT-Tokens