Data Binding in GooWee is based on the concept of function objects (occasionally known as callbacks, first-class functions, functors, or delegates). In GML you can pass a function reference as a parameter in another function, that is providing this behaviour.

There is a class named `DataBind` receiving two functions in arguments `target_setter` and `source_getter`. `target_setter` should be a one-argument function that modifies the data of some entity you want, based on this argument. `source_getter` should be a no-argument function that returns some data from other entity. More will be explained in the next sections.

You should then call `update()` method of the corresponding DataBind instance right after you change source entity data.

## General form of Data Binding
You'll need to specify setter and getter functions in arguments of `DataBind(target_setter, source_getter)`:

```js
bind = new DataBind(function(value) { some_thing.value = value; }, function() { return other_thing.value; });
```

This will bind `some_thing.value` to `other_thing.value`. By calling `bind.update()` after you change `other_thing.value`, it will invoke getter and setter functions respectfully which result the calling of `some_thing.value = other_thing.value` equivalent code.

In getter and setter you can receive and modify any values you like even inside nested data structures or by functions:

```js
bind = new DataBind(
    function(new_value) { some_thing.value_change(new_value); },
    function() { return other_thing.array[0].value; }
);
```

```js
bind = new DataBind(
    function(new_list) { ds_list_copy(some_thing.list, new_list); },
    function() { return other_thing.list; }
);
```

<details>
<summary>Non-GMEdit code</summary>
<p>

```js
bind = new gw_DataBind(function(value) { some_thing.value = value; }, function() { return other_thing.value; });
```

</p>
</details>

## Helper macro functions
You also have some helper macro functions (only for [GMEdit](https://github.com/GameMakerDiscord/GMEdit) users, as it's using [#mfunc](https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23mfunc-magic) magic) for simpler and cleaner Data Binding, such as `bind_property`, `bind_getter`, `bind_setter` and some others that will be described in the next section.

`bind_property(ref, func)` is used for accessing GooWee Controls' properties as a source or target of bindings, so if you do:

```js
bind = new DataBind(bind_property(label_name, text), function() { return other_thing.value; });
```

It will bind `label_name.text` property to `other_thing.value`. For non-GMEdit users: `bind_property` is a wrapper around `method(control_name, control_name.property)`.

`bind_getter(value)` is a shortcut for common getter function, so instead of writing `function() { return other_thing.value }` like in example above you may write:

```js
bind = new DataBind(bind_property(label_name, text), bind_getter(other_thing.value));
```

`bind_setter(value)` is the same thing, but for setter function, so the very first example on this page may be rewritten shorter as:

```js
bind = new DataBind(bind_setter(some_thing.value), bind_getter(other_thing.value));
```

## DataContext
There is also a concept of DataContext. DataContext is a function that returns some data of complex type such as instance, struct, array, ds_* or function (basically anything that had an accessor, either dot or brackets, plus parentheses) that can't be accessed directly for some reason. `bind_poperty` for example is DataContext because it is a function returning properties of Controls which may be structs in some cases.

To use DataContexts in binding, there are two [macro](https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23mfunc-magic) helper functions in GooWee: `bind_access` and `bind_mutate` for getter and setter.

`bind_access(datacontext, datapointer)` is a getter for DataContext values. For example, to access a 0s element of array returned by some function you do:

```js
var access = bind_access(array_func(), out[0]);
```

Which is doing an equivalent for `array_func()[0]`. You should always use `out` to access DataContext. You can also chain accessors, so you may do something like:

```js
var access = bind_access(wow_func(), out[| 1][# 2, 3]().wow);
```

To get a value from a function returning a list of grids of methods that return structs (wow!).

Using of that access functions in Data Binding is pretty straightforward. Here is an example of binding `some_thing.value` to the top margin of a Label control:

```js
bind = new DataBind(bind_setter(some_thing.value), bind_access(bind_property(label_name, margin), out.top.value));
```

`bind_mutate(datacontext, datapointer)` is the same thing but as a setter of DataContext values. So for example to bind Control's width to some value you do:

```js
bind = new DataBind(bind_mutate(bind_property(label_name, size), out.width.value), bind_getter(other_thing.value));
```

`bind_access` and `bind_mutate` are basically wrappers around `DataAccess` and `DataMutate` classes so that examples above can be coded with that like so:

```js
bind = new DataBind(
    bind_setter(some_thing.value),
    new DataAccess(bind_property(label_name, margin), function(out) { return out.top.value; })
);
```

```js
bind = new DataBind(
    new DataMutate(bind_property(label_name, size), function(out, val) { out.width.value = val }),
    bind_getter(other_thing.value)
);
```

<details>
<summary>Non-GMEdit code</summary>
<p>

```js
bind = new gw_DataBind(
    function(value) { some_thing.value = value; },
    new gw_DataAccess(method(label_name, label_name.margin), function(out) { return out.top.value; })
);
```

```js
bind = new gw_DataBind(
    new gw_DataMutate(method(label_name, label_name.size), function(out, val) { out.width.value = val }),
    function() { return other_thing.value; }
);
```

</p>
</details>