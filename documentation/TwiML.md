TwiML support is based on the [Builder][builder] library. This document is not
intended to be a guide to all TwiML Verbs and Nouns and their attributes.
Consult the official [TwiML documentation][twiml] for the complete reference.

You can construct a TwiML response like this:

```ruby
require 'twilio-ruby'

response = Twilio::TwiML::VoiceResponse.new do |r|
  r.say('hello there', voice: 'alice')
  r.dial(caller_id: '+14159992222') do |d|
    d.client 'jenny'
  end
end

# print the result
puts response.to_s
```

This will print the following (except for the whitespace):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say voice="alice">hello there</Say>
  <Dial callerId="+14159992222">
    <Client>jenny</Client>
  </Dial>
</Response>
```

[builder]: http://builder.rubyforge.org/
[twiml]: http://www.twilio.com/docs/api/twiml