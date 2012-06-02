* **0.3.0** June 02, 2012
 * Hook's interface now uses a hash for the "variable" parameter part.
 * Hookable singleton classes can be defined through the `Hookable::make_hooks` or the class can be registered to automatically create hookable objects through `Hookable::def_hookable`.
 * Hookable (that include Hookable or are registered through `::make_hooks`/`::def_hookable`) values are now supported for bindable attributes. This means that if the value changes, the bound attributes will be notified.
 * <font color=red>This version is incompatible with previous versions.</font>

* **0.2.1** May 20, 2012
 * Added support for named hooks.
 * Added `Regexp` support for validation in bindable attributes.

* **0.2.0** May 20, 2012
 * Another version of `HookableArray` with clearer method hooks and wrappers.
 * In `HookableArray` changed hook `#on_assign` (for `#[]=`) to `#on_store`.
 * `HookableHash` class added.

* **0.1.0** May 1, 2012
 * `HookableArray` class added.

* **0.0.5** April 30, 2012
 * Bug: Fixed broken `Bindable#get_bindable_attr`. Previous version yanked due to this bug.
 * Documentation for `#on_changed`.

* **0.0.4** April 30, 2012 (<font color="red">_yanked_</font>)
 * Blocking creation of bindable attribute if it wasn't defined in metadata.

* **0.0.3** April 30, 2012
 * Same as version 0.0.2, but with updated Readme.

* **0.0.2** April 29, 2012 (<font color="red">_yanked_</font>)
 * Some initial bugs (due to refactoring) corrected.
 * Unified `:readable` and `:writable` options in bindable attributes as `:access`.
 * Bug: defining hooks with wrong type (Symbol).
 * Tested yanking of a gem. :)

* **0.0.1** April 28, 2012
 * First version