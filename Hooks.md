Ducktape comes with an observer pattern module that provide event notification, called hooks. These hooks can be used as a stand-alone feature. Additionally they are what power the `#on_changed` method for [[bindable attributes]].

You can easily define a hook by using `Hookable::def_hook`:

```ruby
class X
  include Ducktape::Hookable

  def_hook :on_loaded #define one or more hooks

  def load
    # do other stuff here

    call_hooks :on_loaded
  end
end

def called_load(event, owner, _)
  puts "#{owner.class}<#{owner.object_id.to_s(16)}> called #{event.inspect}"
end

x = X.new

x.on_loaded method(:called_load)

#if we hadn't called #def_hook we could still use:
#x.add_hook :on_loaded, method(:called_load)

x.load
```

The output should be something like:
```ruby
=> 'X<14e35b4> called "on_loaded"'
```

Hooks have three parameters:
 * the name of the event (e.g.: `:on_loaded`),
 * the object that is calling the hooks (typically `self`, which is the default value for this parameter),
 * a hash with all other user defined parameters. As an example, [[Bindable attributes|Bindable-attributes#hookable-change-notifications]] already have this parameter defined.

## Named hooks

It is possible to define a hook by providing a method name. This makes it possible to separate logic from definition.
Note that the method must exist for the instance that calls the hooks (through `#call_hooks` or `#call_handlers`).

```ruby
#class logic file

class Y
  include Ducktape::Hookable

  def called_load(event, owner, _)
    puts "loaded #{self}" #self == owner
  end

  def load
    #do some stuff here

    call_hooks :on_loaded
  end
end
```

```ruby
#instance definition file

x = Y.new.tap { |y| y.on_loaded :called_load }

x.load
```

The output should be something like:
```ruby
=> "loaded Y<3539af>"
```

This also allows to dynamically bind the hook by overriding the method.

```ruby
#taking the same instance from before

x.define_singleton_method(:called_load) { puts "singleton #{self} has loaded" }
```

The output should now be:
```ruby
=> "singleton Y<3539af> has loaded"
```

## Removing hooks

To remove all hooks from an object call the `#clear_hooks` method. To remove all hooks from a single event, pass the name of the event as a parameter. The next section has an example of this.

To remove a single hook from an event, call the `#remove_hook` with the name of the event, and the hook name or hook proc corresponding with how the hook was added.

## Handlers

Handlers are like hooks, but stop execution at the first call that returns a value other than `false` or `nil` and returns that value. To call the hooks as if they were handlers, instead of using `#call_hooks` use the `#call_handlers` method, with the same parameters.