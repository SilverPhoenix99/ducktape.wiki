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

## Hookable change notifications

If you don't want to create a bindable object, you can still watch for changes in a BA by using the public instance method `#on_changed`, which is provided through the [[Hookable|Hooks]] module.

Here's an example:

```ruby
def attribute_changed(event, caller, parms)
  puts "#{caller.class}<#{caller.object_id.to_s(16)}> called the event #{event.inspect} and changed the attribute #{parms[:attribute].inspect} from #{parms[:old_value].inspect} to #{parms[:value].inspect}"
end

class X
  include Ducktape::Bindable

  bindable :name, validate: [String, Symbol], default: ''
  bindable :age, validate: Integer, default: 0
  bindable :points, validate: Integer, default: 0

  def initialize(name, age, points)
    self.name = name
    self.age = age
    self.points = points

    # You can hook for any method available
    %w'name age points'.each { |k, v| on_changed k, method(:attribute_changed) }
  end
end

# oops, a misspelling in the name...
x = X.new('Richad', 23, 150)

# It's also useful to see changes outside of the class:
x.on_changed('name') { |_, _, parms| puts "Hello #{parms[:value]}!" }

# let's fix the misspelled name
x.name = 'Richard'
```

After calling `#name=`, the output should be something like:

```
Hello Richard!
X<328c884> called the event :on_changed and changed the attribute "name" from "Richad" to "Richard"
=> "Richard"
```

The `:on_changed` hook (not the `#on_changed` method itself) has the following arguments:
* the name of the event (in this case, `'on_changed'`)
* the caller/owner of the BA (the instance that sent the message),
* a hash containing
 * the name of the BA (e.g.: `:attribute => 'age'`),
 * the new value (`:value`),
 * the old value (`:old_value`)

## Hookable values

BA's can also be set with [[hookable values|Hooks: Hookable objects]]. You can then, for example, call methods on the value itself that modify it's state and the BA will know about it, and call the respective hooks.