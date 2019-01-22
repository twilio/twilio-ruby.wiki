This is an upgrade guide for moving from 4.x to 5.x versions of the `twilio-ruby` helper library.

**Note: twilio-ruby 5.x only supports Ruby 2.0+ due to both 1.8.x/1.9.x reaching End of Life**

## Accessing Resources
```ruby
# Old
call = @client.account.calls.get('CA123xxx')
```

```ruby
# New
call = @client.api.v2010.account.calls('CA123xxx').fetch
## OR
call = @client.api.account.calls('CA123xxx').fetch
```

The new library makes Twilio API subdomains (Lookups, Conversations, Monitor, etc.) first-class citizens. You can now also pin your interactions to the Twilio API to specific versions of that API (so here, `.v2010.` ensures we always talk to the 2010-04-01 version of the API). This allows you to migrate portions of your code to future versions independently without having to do a full upgrade when you update the library.

You'll also notice you have to call `fetch` at the end to get the actual instance of a `Call`. This is because `.calls('CAxxx')` returns a "Context", which we can then `fetch` to retrieve an "Instance", with all of it's properties attached. This allows for better network efficiency and makes it more clear when the library is actually performing HTTP interactions.

```ruby
> workspace = @client.taskrouter.workspaces('WSxxx')
#=> <WorkspaceContext ...>
> workspace.fetch
#=> <WorkspaceInstance status='active'...>
```

## Listing Resources
There are now 2 ways to get a list of resources: `list` and `stream`.
- `list` does exactly what it used to: it returns an `Array` that contains the Instances of resources.
```ruby
> @client.api.account.messages.list
#=> [#<MessageInstance ..>, #<MessageInstance ..>, ...]
```
- `stream` returns an `Enumerable` that can be passed to a block, it efficiently pages the list of resources for you and will pass `limit` amount of instances to the block (or every resource in the entire list, if no `limit` is set).
```ruby
> @client.api.account.messages.stream(limit: 5).each {|m| puts m.sid}
MS111xxx
MS222xxx
MS333xxx
MS444xxx
MS555xxx
```

### Paging
The library now automatically handles paging for you! In both `list` and `stream`, you can specify the amount of instances you want to grab (`limit`), the maximum size you want each page fetch to be (`page_size`), and the maximum amount of pages to fetch (`page_limit`). The library will then handle the rest for you (as efficiently as possible)!

```ruby
@client.api.account.incoming_phone_numbers.stream(limit: 3000, page_size: 100) do |number|
  puts number.phone_number
end
```

```ruby
> @client.conversations.completed.list(page_size: 100, page_limit: 10).size
#=> 1000
```

## Proper Types
`twilio-ruby` resources now serialize/deserialize appropriate types. For example, in 4.x, a date would be represented as a `String`, leaving it up to you to serialize/deserialize strings into usable types. In 5.x, we deal with `Time` and `Date` objects:

```ruby
# Old
feedback = @client.account.calls.feedback_summary.create(start_date: '2016-01-01', end_date: '2016-01-05')
feedback.start_date  #=> "2016-01-01"
```

```ruby
# New
feedback = @client.api.account.calls.feedback_summary.create(start_date: Date.new(2016, 1, 1), end_date: Date.new(2016, 1, 5))
feedback.start_date  #=> #<Date 2016-01-01 ..>
```

## TwiML

- `Twilio::TwiML::Response` was split; `Twilio::TwiML::VoiceResponse`, `MessagingResponse` and others.
- You don't need to title case methods and params any longer
- dial/message methods don't take a default arg anymore

```ruby
# Old
twiml = Twilio::TwiML::Response.new do |r|
  r.Dial(user.phone_number, callerId: twilio_number)
end
```

```ruby
# New
twiml = Twilio::TwiML::VoiceResponse.new do |r|
  r.dial(number: user.phone_number, caller_id: twilio_number)
end
```


## Configurable HTTP Client
You can now plug your own HTTP client into the Twilio::REST client! Just make a wrapper that conforms to the Twilio::HTTP::HttpClient Interface. Then, pass an initialized object into the Twilio::REST::Client:

```ruby
custom_client = MyCustomClient.new
@client = Twilio::REST::Client.new('ACxxx', 'AUTHTOKEN', http_client: custom_client)
```

Faraday is used by default, so you can also plug in any [Faraday adapter](https://github.com/lostisland/faraday):

```ruby
@client.http_client.adapter = :typhoeus
```

## Error handling

There are new classes to rescue errors from. The new library now uses the `Twilio::REST::RestError` class.

```ruby
# Old
begin
  call = @client.account.calls.get('CA123xxx')
rescue Twilio::REST::RequestError => e
  logger.log(e.message)
end
```

```ruby
# New
begin
  call = @client.account.calls('CA123xxx').fetch
rescue Twilio::REST::RestError => e
  logger.log(e.message)
end

```
