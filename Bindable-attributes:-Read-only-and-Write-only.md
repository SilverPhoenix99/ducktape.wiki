[[Bindable attributes|Bindable attributes]] (a.k.a. BA's) can be read-only and write-only. Read-only BA's are useful for reverse only bindings or when the object itself changes the value through the protected method `#set_value`. On the other hand, write-only BA's are best used as sources, though the owner object can still call the `#get_value` to get the value of the BA.

To define a BA as read-only or write-only, use the `:access` modifier.

Here's an example of read-only and write-only BA's:

```ruby
class X
  include Ducktape::Bindable

  bindable :name, access: :readonly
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