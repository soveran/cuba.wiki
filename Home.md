Welcome to the cuba wiki!

## Testing

Example of integration testing a simple Cuba application in `app.rb` with cutest and capybara:

`app_test.rb`
```ruby
require "cutest"
require "capybara/dsl"
require "app"

Capybara.app = Cuba
extend Capybara

test "should display hello world" do
  visit "/"
  assert has_content?("Hello World")
end
```

Run with `cutest app_test.rb`
