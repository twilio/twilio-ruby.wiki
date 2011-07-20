# Documentation: TwiML

TwiML support is based on the [builder][1] library. You can construct a TwiML
response like this:

``` ruby
# Build up a response
response = Twilio::TwiML::Response.new do |r|
  r.Say 'hello there', :voice => 'woman'
  r.Dial :callerId => '+14159992222' do |d|
    d.Conference '1234'
  end
end

# print the result
puts response.text
```

This will print the following (except for the whitespace):

```
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say voice="woman">hello there</Say>
  <Dial callerId="+14159992222">
    <Conference>1234</Conference>
  </Dial>
</Response>
```

[1]:http://builder.rubyforge.org/