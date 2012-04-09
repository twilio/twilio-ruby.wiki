# Upgrading Your twiliolib Code

There are a lot of good reasons to use the new twilio-ruby api, as demonstrated
in the [README](../#readme) and other documentation.

Using the old twiliolib code, you probably wrote something like the following:

``` ruby
require 'twiliolib'

# Twilio AccountSid and AuthToken
ACCOUNT_SID = 'ACXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
ACCOUNT_TOKEN = 'YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY'

account = Twilio::RestAccount.new(ACCOUNT_SID, ACCOUNT_TOKEN)

# Set up the data payload for the SMS
d = {
    'From' => CALLER_ID,
    'To' => '415-555-1212',
    'Body' => 'Hello there!',
}

# Send the HTTP request and get back the response
resp = account.request("/#{API_VERSION}/Accounts/#{ACCOUNT_SID}/SMS/Messages", 'POST', d)

if resp.kind_of? Net::HTTPSuccess
  # Handle success case...
else
  # Handle error case...
end
```

With the new twilio-ruby library, you would want to write something like:

``` ruby
require 'twilio-ruby'

# Twilio AccountSid and AuthToken
ACCOUNT_SID = 'ACXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
ACCOUNT_TOKEN = 'YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY'

# Create a Twilio REST client object using your Twilio account ID and token
client = Twilio::REST::Client.new(ACCOUNT_SID, ACCOUNT_TOKEN)

# Send the request and get a response
begin
  client.account.sms.messages.create({
    :from => CALLER_ID,
    :to => '415-555-1212',
    :body => 'Hello there!',
  })
rescue Exception => e
  # Handle error case...
end

# Handle success case...
```