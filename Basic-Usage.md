# Basic Usage

## Passing Variables to New Instances

To pass variable customizations to a runtime-created instance:

- Add `_ext` after `instance_create_layer` or `instance_create_depth`
- Append an options struct parameter with keys representing variables to change in the new instance

The variable changes will be applied before the Create event, but after the Pre-Create event where Object Variables and other engine-level setup take place.

```
instance_create_layer_ext(x, y, "Instances", obj_bullet, {
	sprite_index: spr_grapeshot,
	hspeed: 5
});
```

## Adding Methods to New Instances

You can add inline methods to the options struct to add methods to the new instance. They will be re-bound to the perspective of the new instance.

```
var inst = instance_create_depth_ext(32, 64, 100, obj_thing, {
	sprite_index: spr_customized_thing,
	selfIdentifyPopup: function() {
		show_message("I am an instance of " + object_get_name(object_index));
	},
});
inst.selfIdentifyPopup(); //Shows "I am an instance of obj_thing"
```

*Finer point: Notice that only methods bound to the options struct parameter will be re-bound to the new instance. Methods already bound to other things will not be changed.*

```
var inst = instance_create_depth_ext(96, 96, 50, obj_thing, {
	foreignMethod: method({ name: "World" }, function() {
		show_message("Hello " + name + "!");
	});
});
inst.foreignMethod(); //Shows "Hello World!" even if obj_thing doesn't have a name variable
```
