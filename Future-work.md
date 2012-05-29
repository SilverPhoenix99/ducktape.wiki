* Define auto-wrappers for Hookable objects (e.g.: `make_hooks(:[]= => :on_store`). This will make it possible to monkey patch classes and create hookable singletons.
* Hooks will have a simpler and more generic interface, to avoid having to know the parameter order. Instead of specifying the parameters with a given (hardly memorable) order, a hash is passed with the parameters: `#call_hooks(event, caller, parameters = {})`.
* Add built-in support for hookable arrays and hashes in bindable attributes.
* More complex binding source paths instead of just the member name (e.g.: ruby like 'a.b.c' or xml like 'a/b/c').
* Multi-sourced BA's.