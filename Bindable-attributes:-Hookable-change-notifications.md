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