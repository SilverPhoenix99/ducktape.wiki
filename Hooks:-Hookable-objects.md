If you were given a non hookable object and you wish for some of it's method to become hookable, `ducktape` provides you with that ability. Hookable methods can be created through the `Hookable::make_hooks` or `Hookable::make_handlers` methods. Here's an example on how to make a hookable `Array#shift` method:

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
```
x.on_shift [#<OpenStruct args=[], method=:shift, result=0, event="on_shift", caller=[1, 2, 3, 4, 5, 6, 7, 8, 9]>]
=> 0
```

Obviously, this method can be directly used on classes, but it will affect all objects of that class:

```ruby
class Array
  include Ducktape::Hookable
  
  make_hooks :shift
end
```

This can be undesirable, so it is not provided by default in `ducktape`. You can activate this feature for `Array`, `Hash` or `String` classes by requiring the corresponding `ducktape/ext/array`, `ducktape/ext/hash` or `ducktape/ext/string` file.

Writing all this code can be cumbersome, so a `Ducktape::def_hookable` and a `Ducktape::hookable` methods are provided. The first one defines what methods are to be considered hookable for what class. The second one changes an instance, wrapping the methods specified in `Ducktape::def_hookable` to become hookable. This method always returns the object that was provided for the parameter so that the method can be used inline with the object creation.

Here's an example of how to use these methods:

```ruby
# define the #on_shift and #on_append events and make #shift and #<< hookable
Ducktape.def_hookable Array, 'shift', '<<' => 'append'

x = Ducktape.hookable 10.times.to_a
x.on_shift { |*args| puts "on_shift #{args.inspect}" }

x.shift
```

Output:
```
on_shift [#<OpenStruct args=[], method=:shift, result=0, event="on_shift", caller=[1, 2, 3, 4, 5, 6, 7, 8, 9]>]
=> 0
```

By default, the `Array`, `Hash` and `String` classes are already registered and you can call `Ducktape::hookable` with those types of objects.