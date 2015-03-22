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

## Removing bindings

To remove a previously defined binding call the `#unbind_source(attr_name)` method. To remove all bindings for a given object, call the `#clear_bindings` method.

## Read only / Write only

BA's can be read-only and write-only. Read-only BA's are useful for reverse only bindings or when the object itself changes the value through the protected method `#set_value`. On the other hand, write-only BA's are best used as sources, though the owner object can call the `#get_value` to get the value of the BA.

To define a BA as read-only or write-only, use the `:access` modifier.

Here's an example of read-only and write-only BA's:

```ruby
class X
  include Ducktape::Bindable

  bindable :name, access: :readonly

  #no need for this now
  #
  #def initialize(name = 'John')
  #  self.name = name
  #end
end

class Y
  include Ducktape::Bindable

  bindable :other_name, access: :writeonly
end

x = X.new
y = Y.new

y.bind :other_name, x, :name, :reverse
y.other_name = 'Alex'

puts x.name
```

Output:
```ruby
=> "Alex"
```

## Default values

You can set default values for your BA:

```ruby
class X
  include Ducktape::Bindable

  bindable :name, default: 'John'

  #we don't need to do this now:
  #
  #def initialize(name = 'John')
  #  self.name = name
  #end
end
```

## Validation

You can do validation on a BA.

Following the last example we could validate `:name` as a String or a Symbol:

```ruby
class X
  include Ducktape::Bindable

  bindable :name, default: '', validate: [String, Symbol]

  def initialize(name)
    self.name = name
  end
end
```

In this case, name cannot be `nil`. It you wanted `nil` to be a valid, for example, you would just need to include it in the validation list:

```ruby
  bindable :name, validate: [String, Symbol, nil]
```

Validation works with procs as well. In this case, a proc must have a single parameter which is the new value.

```ruby
class X
  include Ducktape::Bindable

  bindable :name, validate: ->(value){ !value.nil? }

  def initialize(name)
    self.name = name
  end
end
```

Additionally, it has built-in support for regular expressions and ranges:

```ruby
class X
  include Ducktape::Bindable

  bindable :name, validate: [/ruby/, nil]
  bindable :rank, validate: [0..100, nil]

  def initialize(name, rank)
    self.name = name
    self.rank = rank
  end
end

# passes
X.new('rubygems', 1)

# fails
begin
  X.new('diamonds', 2)
rescue => e
  puts e.message
end

# also fails
begin
  X.new('ruby mri', -1)
rescue => e
  puts e.message
end
```

Validation also works with any kind of objects. For example, to make an enumerable:

```ruby
class X
  include Ducktape::Bindable

  # place attribute will only accept assignment to these three symbols:
  bindable :place, default: :first, validate: [:first, :middle, :last]
end
```

In short, you can have a single object or a proc, or an array of objects/procs to validate. If any of them returns "true" (i.e., not `nil` and not `false`), then the new value is accepted. Otherwise it will throw an `InvalidAttributeValueError`.

## Coercion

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

## <a id="Hookable-change-notifications"/>Hookable change notifications

You can watch for changes in a BA by using the public instance method `#on_changed`. Here's an example:

```ruby
def attribute_changed(event, caller, parms)
  puts "#{owner.class}<#{caller.object_id.to_s(16)}> called the event #{event.inspect} and changed the attribute #{params[:attribute].inspect} from #{params[:old_value].inspect} to #{params[:value].inspect}"
end

class X
  include Ducktape::Bindable

  bindable :name, validate: [String, Symbol]
  bindable :age, validate: Integer
  bindable :points, validate: Integer

  def initialize(name, age, points)
    self.name = name
    self.age = age
    self.points = points

    # You can hook for any method available
    %w'name age points'.each { |k, v| on_changed k, method(:attribute_changed) }
  end
end

# oops, a misspelling...
x = X.new('Richad', 23, 150)

# It's also useful to see changes outside of the class:
x.on_changed('name') { |_, _, parms| puts "Hello #{parms[:value]}!" }

x.name = 'Richard'
```

After calling `#name=`, the output should be something like:

```ruby
=> "Hello Richard!"
=> 'X<14e35b4> called the event "on_changed" and changed the attribute "name" from "Richad" to "Richard"'
```

The `#on_changed` hook (not the `#on_changed` method itself) has the following arguments:
* the name of the event (in this case, `'on_changed'`)
* the caller/owner of the BA (the instance that sent the message),
* a hash containing
 * the name of the BA (e.g.: `:attribute => 'age'`),
 * the new value (`:value`),
 * the old value (`:old_value`)

## Hookable values

BA's can be set with hookable values. When that value changes, the bound objects will be notified and call their respective hooks. So, instead of doing this:

```ruby
x.name = x.name.chop
```

it is possible to simply do:

```ruby
x.name.chop!
```

A hookable object can be created through the `Hookable::make_hooks` or `Hookable::make_handlers` methods. Here's an example to make a hookable `Array#shift` method.

```ruby
x = 10.times.to_a

class << x
  include Ducktape::Hookable

  make_hooks :shift
end

x.on_shift { |*args| puts "x.on_shift #{args.inspect}" }

x.shift
```

The output is:

```ruby
=> 'x.on_shift ["on_shift", [1, 2, 3, 4, 5, 6, 7, 8, 9], {:event=>:shift, :args=>[], :result=>0}]'
```

Obviously, this method can be directly used on classes, but it will affect all objects of that class:

```ruby
class Array
  include Ducktape::Hookable
  
  make_hooks :shift
end
```

This can be undesirable, so it is not provided by default in ducktape. You can activate this feature for `Array`, `Hash` or `String` classes by requiring the corresponding `ducktape/ext/array`, `ducktape/ext/hash` or `ducktape/ext/string` file.

Writing all this code can be cumbersome, so a `Ducktape::def_hookable` and a `Ducktape::hookable` methods are provided. The first one defines what methods are to be considered hookable for what class. The second one changes an object, wrapping some of its methods (the ones specified in `::def_hookable`) to become hookable. This method always returns the object that was provided for the parameter so that the method can be used inline with the object creation.

Here's an example of how to use these methods:

```ruby
# define the #on_shift and #on_append methods and make #shift and #<< hookable
Ducktape.def_hookable(Array, 'shift', '<<' => 'append')

x = Ducktape.hookable 10.times.to_a
x.on_shift { |*args| puts "on_shift #{args.inspect}" }

x.shift
```

Output:

```ruby
=> 'on_shift ["on_shift", [1, 2, 3, 4, 5, 6, 7, 8, 9], {:event=>"shift", :args=>[], :result=>0}]'
```

By default, the `Array`, `Hash` and `String` classes are already registered and you can call `Ducktape::hookable` with those types of objects.