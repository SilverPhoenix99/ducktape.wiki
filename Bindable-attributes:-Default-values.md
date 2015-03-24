You can set default values for your [[Bindable attributes]]:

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

Note that if you introduce [[validation|Bindable attributes: validation]] without allowing `nil`, you must provide a default value, otherwise Ducktape will complain about the value not being initialized.