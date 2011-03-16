Welcome to the Cuba wiki!

## Testing

Example of integration testing a simple Cuba application in `app.rb` with Cutest and Capybara:

`app_test.rb`

```ruby
require "cuba/test"
require "app"

scope do
  test "Homepage" do
    visit "/"

    assert has_content?("Hello world!")
  end
end
```

Run via `cutest app_test.rb`
