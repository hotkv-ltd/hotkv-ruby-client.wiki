This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-ruby-client#readme). The README is the full guide and is always the most current.

## Install

Add it to your Gemfile:

```ruby
gem "hotkv"
```

or install it directly:

```
gem install hotkv
```

Requires Ruby 3.0 or newer. Built and verified against HotKV server
v0.3.0 (see [Compatibility](https://github.com/hotkv-ltd/hotkv-ruby-client#compatibility)).

## Quick start

```ruby
require "hotkv"

client = HotKV::Client.new(url: "hotkv://localhost:6379")

client.set("greeting", "hello")
client.get("greeting") # => "hello"

client.close
```
