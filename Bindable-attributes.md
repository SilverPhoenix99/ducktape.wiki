Bindable attributes (BA) work just like normal attributes. To assign a BA to a class you just need to declare it like an attr_accessor:

```ruby
require 'ducktape'

class X
  include Ducktape::Bindable

  bindable :name

  def initialize(name)
    self.name = name
  end
end
```

## Binding

BA's, like the name hints, can be bound to other BA's:

```ruby
class X
  include Ducktape::Bindable

  bindable :name
end

class Y
  include Ducktape::Bindable

  bindable :other_name
end

x = X.new

y = Y.new
y.other_name = Ducktape::BindingSource.new(x, :name)

x.name = 'Richard'

puts y.other_name
```

Output:
```ruby
=> "Richard"
```

Since `BindingSource`'s are common, you can call `#bind` instead of manually creating one. Using the previous example, we could rewrite the binding like this:

```ruby
y.bind :other_name, x, :name
```

There are three types of direction for `BindingSource`:
* `:both` - (default) Changes apply in both directions.
* `:forward` - Changes only apply from the binding source BA to the destination BA.
* `:reverse` - Changes only apply from the destination BA to the binding source BA.

Here's an example of `:reverse` binding (very similar to the previous):

```ruby
class X
  include Ducktape::Bindable

  bindable :name
end

class Y
  include Ducktape::Bindable

  bindable :other_name
end

x = X.new

y = Y.new
y.bind :other_name, x, :name, :reverse
# same as: y.other_name = Ducktape::BindingSource.new(x, :name, :reverse)

y.other_name = 'Mary'

puts x.name
puts y.other_name
```

Output:
```ruby
=> "Mary"
=> "Mary"
```

But if you then do:

```ruby
x.name = 'John'

puts x.name
puts y.other_name
```

the output will be:
```ruby
=> "John"
=> "Mary"
```