You can do validation on a [[Bindable attribute|Bindable attributes]].

Following the [[main example|Bindable attributes]], we could validate `:name` as a String or a Symbol:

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

Please refer to the [[default values|Bindable attributes: Default values]] page, for notes about `nil` values.

Validation works with procs as well. In this case, a proc must have a single parameter which is the new value.

```ruby
class X
  include Ducktape::Bindable

  bindable :name, validate: ->(value) { !value.nil? }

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

In short, you can have a single object or a proc, or an array of objects/procs to validate. If any of them returns a _"truthy"_ value (i.e., not `nil` and not `false`), then the new value is accepted. Otherwise it will throw an `InvalidAttributeValueError`.