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