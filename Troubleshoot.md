## EOF Error
If you are using the `rest-client` gem in your application, The rest-client gem overrides Net::HTTP and is **not** thread-safe (as of 1.6.7). If you experience a `EOF Error` while using the this gem with a parallel processor (such as Sidekiq), there are two options:

- Remove the `rest-client` gem
- Instantiate the Twilio Client in the worker.