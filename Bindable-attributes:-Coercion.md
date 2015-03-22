While validation can help knowing when things aren't what we expect, sometimes what we really want is to force a value to remain in a domain. This is where coercion comes in.

For example, we would like for a float value to remain between 0 and 1, inclusively. If the value goes out of scope, then we want to clamp it to remain between 0 and 1. Additionally, we want other numerical types to be valid, and converted to floats.

```ruby
class X
  include Ducktape::Bindable

  bindable :my_float,
    validate: Numeric,
    default: 0.0,
    coerce: ->(owner, value) { value = value.to_f; value < 0.0 ? 0.0 : (value > 1.0 ? 1.0 : value) }
end

x = X.new
x.my_float = 2.0

puts x.my_float
```

The output would be:
```ruby
=> 1.0
```

Note that if validation is defined, then it will only happen after coercion is applied.