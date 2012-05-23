Ducktape comes with hooks that provide event notification to observer objects. Hooks are what power the `#on_changed` method for bindable attributes.

You can easily define a hook by using `::def_hook`:

```ruby
def called_load(event, owner)
  puts "#{owner.class}<#{owner.object_id.to_s(16)}> called #{event.inspect}"
end

class X
  include Ducktape::Hookable

  def_hook :on_loaded #define one or more hooks

  def load
    # do other stuff here

    call_hooks(:on_loaded)
  end
end

x = X.new

x.on_loaded method(:called_load)

#if we didn't create a hook with def_hook we could still use:
#x.add_hook :on_loaded, method(:called_load)

x.load
```

The output should be something like:
```ruby
=> 'X<14e35b4> called "on_loaded"'
```

## Named hooks

It is possible to define a hook by providing a method name. This makes it possible to separate logic from definition.
Note that the method must exist for the instance that calls the hooks (through `#call_hooks` or `#call_handlers`).

```ruby
#class logic file

class Y
  def called_load(event, owner)
    puts "loaded #{self}" #self == owner
  end

  def load
    #do some stuff here

    call_hooks(:on_loaded)
  end
end
```

```ruby
#instance definition file

x = Y.tap do |y|
  y.on_loaded :called_load
end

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

## Hookable arrays and hashes

A `Ducktape::HookableArray` is a wrapper for arrays that allows you to add hooks to modifiers of the array. The same concept applies to `Ducktape::HookableHash` in relation to hashes.
To add a hook to a specific modifier you just have to pass a block to a method that has the same name as the modifier, prefixed with `on_`.

There are three exceptions to the naming convention:
* `HookableArray#<<`: pass the hook through the `#on_append` method.
* `HookableArray#[]=`: pass the hook through the `#on_store` method.
* `HookableHash#[]=`: pass the hook through the `#on_store` method.

The parameters for all the hooks are very similar to the ones used for bindables:
* the name of the event (for example, `'on_store'`)
* the instance of `HookableArray` or `HookableHash` that triggered the hook
* an array of the arguments that were passed to the method that triggered the hook (for example, the index and value of the `#[]=` method)
* and the result of the call to the method

Additionally, there is a generic `on_changed` hook, that is called for every modifier. In this case, the parametes are:
* the name of the event (for example, `'on_store'`)
* the instance of `HookableArray` or `HookableHash` that triggered the hook
* the name of the method (`'[]='`, `'<<'`, `'sort!'`, etc...) that triggered the hook
* an array of the arguments that were passed to the method that triggered the hook (for example, the index and value of the `#[]=` method)
* and the result of the call to the method

Here is an example that shows how to use the hooks on a `HookableArray`:

```ruby
a = Ducktape::HookableArray[1, :x] #same as new()
a.on_append do |event, owner, args, result|
  puts "#{event.inspect}, #{owner.class}<#{owner.object_id.to_s(16)}>, #{args.inspect}, #{result.inspect}"
end

a.on_changed do |event, owner, name, args, result|
  puts "#{event.inspect}, #{owner.class}<#{owner.object_id.to_s(16)}>, #{name.inspect}, #{args.inspect}, #{result.inspect}"
end

a << 'hi'
```

The output would be something like:
```ruby
=> '"on_append", Ducktape::HookableArray<37347c>, ["hi"], [1, :x, "hi"]'
=> '"on_changed", Ducktape::HookableArray<37347c>, "<<", ["hi"], [1, :x, "hi"]'
```

If you then do:
```ruby
a.clear_hooks('on_append')

a << 'bye'
```

The output will only be for the `on_changed` hook, which wasn't removed:
```ruby
=> '"on_changed", Ducktape::HookableArray<37347c>, "<<", ["bye"], [1, :x, "hi", "bye"]'
```