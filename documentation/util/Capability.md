[Home](Home) | [Documentation](Documentation) | [Util](Util) | Capability

----

[Twilio Client Capability Tokens][1] are required for setting up a device to
send and receive calls via [Twilio Client](http://www.twilio.com/api/client).

With twilio-ruby it's easy:

### Allow Incoming Calls

``` ruby
# Set up with your account's Sid and AuthToken.
capability = Twilio::Util::Capability.new @account_sid, @auth_token

# Allow incoming calls, and give the client a name.
capability.allow_client_incoming 'andrew'

# Generate the token string
@token = capability.generate
```

### Allow Outgoing Calls

``` ruby
# Set up with your account's Sid and AuthToken.
capability = Twilio::Util::Capability.new @account_sid, @auth_token

# Allow outgoing calls to an application.
capability.allow_client_outgoing 'AP89a0180a1a4ddf1da954efca349b7a20'

# Generate the token string
@token = capability.generate
```

### Allow Outgoing Calls With Parameters

You can send parameters to your Application's `VoiceUrl` by passing a hash to
`#allow_client_outgoing`. Here we pass along a hypothetical user id.

``` ruby
# Set up with your account's Sid and AuthToken.
capability = Twilio::Util::Capability.new @account_sid, @auth_token

params = {'user_id' => @user.id}

# Allow outgoing calls to an application and pass the user id to your server.
capability.allow_client_outgoing 'AP89a0180a1a4ddf1da954efca349b7a20', params

# Generate the token string
@token = capability.generate
```

[1]:http://www.twilio.com/docs/client/capability-tokens
