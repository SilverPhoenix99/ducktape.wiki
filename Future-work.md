## Documentation
* Document complex binding source paths (e.g.: `'A::b.c[0]'`).
 * [[Bindable attributes: Binding source paths]]
* Document Converters for binding sources.
 * [[Bindable attributes: Binding source Converters]]
* Document support for custom validation classes with registration.
 * [[Bindable attributes: Custom validation]]

## New features
### Non-breaking
* Automatically bind a BA to the `:on_changed` event of it's hookable value on assignment and automatically unbind on unassignment.
* Xml binding (e.g.: `'a/b/c'`).
* Multi-sourced BA's.
* Create DSL for BA construction.
* Add special default event definitions for `Ducktape::def_hookable` and `::def_hook`. For example, define `append` for `<<`. This would allow the code `Ducktape.def_hookable(Array, '<<')` to automatically define the `'on_append'` event.
* Make it possible to add hooks as a object-method_name pair: `on_changed :attribute, [obj, :attribute_changed]`. This looks like a cleaner hook key.
* Add named hooks: `on_changed :attr, [obj, :attr_changed], as: :attr_changed_1`
* A `Bindable` should be a `Hookable`.
* Put attributes (e.g. `@name`) in the `Bindable` object instead of the `BindableAttribute`.

### Breaking
* Strip the `'on_'` prefix in hookable events.
* Unify all event parameters into a single class, since it's easier to know what the passed class is, versus knowing what parameters to expect.
 * For example: `class Event < Struct.new(:event, :caller)`
 * Hooks would simply be `def my_hook(event)`
 * NOTE: Can be made non breaking by confirming the arity of the callee: if == 1 then it's the new way, otherwise it's the old way. There might be edge cases.
* Use module `include` and `prepend` for `Ducktape::hookable`. `prepend` makes `ducktape` unavailable in versions < 2.0:
 * `spec.required_ruby_version = '>= 2'`
* Unify hooks with handlers: pass an option to `#call_hooks` to indicate if it will call hooks as if they are handlers. Something like `call_hooks :on_changed, handler: true`
* Rename default bindable access option, from `:both` to `:readwrite`.

## Tests
* A BA must bind itself to the `:on_changed` event of it's new [[hookable value|Hooks: Hookable objects]].
* A BA with a [[hookable value|Hooks: Hookable objects]] must unbind when that value is changed for another one.