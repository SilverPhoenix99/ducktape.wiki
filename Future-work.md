## Documentation
* Document complex binding source paths (e.g.: `'A::b.c[0]'`).
* Document Converters for binding sources.
* Document support for custom validation classes with registration.

## New features
### Non-breaking
* Xml binding (e.g.: `'a/b/c'`).
* Multi-sourced BA's.
* Create DSL for BA construction.
* Add special default event definitions for `Ducktape::def_hookable` and `::def_hook`. For example, define `append` for `<<`. This would allow the code `Ducktape.def_hookable(Array, '<<')` to automatically define the `'on_append'` event.

### Breaking
* Strip the `'on_'` prefix in hookable events.
* Unify all event parameters into a single class, since it's easier to know what the passed class is, versus knowing what parameters to expect.
 * For example: `class Event < Struct.new(:event, :caller)`
 * Hooks would simply be `def my_hook(event)`

## Tests
* A BA with a [[hookable value|Hooks: Hookable objects]] must unbind when that value is changed for another one.