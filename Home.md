# Table of contents
[[_TOC_]]

# The results of the binding system

Before we dive into the details of how the system works, I feel it's best to see what the actual outcome and usage of the system is (so I can later reference how it all comes together).

Don't worry if it's hard to follow, I stopped being able to tell how it was even working half way through implementing the system, it just does.

### Generating a UI from a file

The main purpose of the binding system is to easily setup controls that can be created and configured from a file.

The file starts off like a normal [asset file](packages-and-assets), then from there you can specify your UI.
Note that this is quite a complex example, in that it showcases most features of the binding system.

```sdlang
type "UI:view" // Legacy, just here so it works for the time being

UI:view {
    name "My UI View"

    template:CustomLabel {
        BasicLabel {
            horizAlignment "Left"
            vertAlignment  "Center"
            text {
                colour "azure"
                fontSize 18
            }
        }
    }

    GridContainer {
        name "grid"
        size 300 300
        showDebugGrid true
        
        columns {
            Definition {
                type "Pixels"
                amount 70
            }        
        }

        rows {
            Definition {
                type "Star"
                amount 1
            }
            Definition {
                type "Star"
                amount 1
            }
        }
        
        CustomLabel {
            text {
                text "Name:"
            }
            property:GridSlot 0 0
        }

        BasicTextBox {
            name "txtName"
            horizAlignment "Stretch"
            size -1 30 // -1 *Must* be used for "Stretch" to take effect.
            property:GridSlot 1 0
        }

        CustomLabel {
            text {
                text "Age:"
            }
            property:GridSlot 0 1
        }

        BasicTextBox {
            name "txtName"
            horizAlignment "Stretch"
            size -1 30
            property:GridSlot 1 1
        }
    }
}
```

The above asset file will produce a view called "My UI View", and can be accessed by using `Systems.assets.get!ViewContainer("My UI View")` as long as it's included in a loaded package.

The UI produced:

![image](uploads/ee8cb29bf95ef52021b452116bef2a80/image.png)

The two biggest advantages of using an external file for UI is, it's a lot easier to mess around with as well as parse through mentally than code (we'll get to that), and that you don't have to recompile the program for the slightest changes (though unfortunately, there is currently no support for hot-reloading the UI while the game is running).

One alternative use case than for simply making a UI, is to use it for a user control. Instead of creating most of the boring parts by hand, you can use a file to cleanly specify the UI, and programmatically add in the rest/interactive stuff. This can then be reused.

To end off this sub section, I will provide a contrast with the asset file by showing the equivalent code to produce the same UI:

```d
auto grid          = new GridContainer();
grid.name          = "grid";
grid.size          = vec2(300, 300);
grid.showDebugGrid = true;

grid.columns ~= GridContainer.Definition(GridContainer.Definition.Type.Pixels, 79);
grid.rows ~= GridContainer.Definition(GridContainer.Definition.Type.Star, 1);
grid.rows ~= GridContainer.Definition(GridContainer.Definition.Type.Star, 1);

void CustomLabel(BasicLabel lbl)
{
    lbl.horizAlignment = HorizontalAlignment.Left;
    lbl.vertAlignment  = VerticalAlignment.Center;
    lbl.text.colour    = Colours.azure;
}

auto lbl1 = new BasicLabel();
CustomLabel(lbl1);
lbl1.text.text = "Name:";
GridContainer.SetGridSlot(lbl1, uvec2(0, 0));
grid.addChild(lbl1);

auto txtName            = new BasicTextBox();
txtName.name            = "txtName";
txtName.horizAlignment  = HorizontalAlignment.Stretch;
txtName.vertAlignment   = VerticalAlignment.Center;
txtName.textObject.text = "[Name here]";
txtName.size            = vec2(-1, 30);
GridContainer.setGridSlot(txtName, uvec2(1, 0));
grid.addChild(txtName);

auto lbl2 = new BasicLabel();
CustomLabel(lbl2 );
lbl2 .text.text = "Age:";
GridContainer.SetGridSlot(lbl2 , uvec2(0, 0));
grid.addChild(lbl2 );

auto txtAge            = new BasicTextBox();
txtAge.name            = "txtAge";
txtAge.horizAlignment  = HorizontalAlignment.Stretch;
txtAge.vertAlignment   = VerticalAlignment.Center;
txtAge.textObject.text = "[Age here]";
txtAge.size            = vec2(-1, 30);
GridContainer.setGridSlot(txtAge, uvec2(1, 0));
grid.addChild(txtAge);
```

# A simple binding

To start off, we'll make a control (without any rendering code, to keep things short) that simply has some public fields, and then we will make a binding for us to use.

### The control class

```d
@UsesBinding!MyControlBinding
class MyControl : UIBase
{
    public string stringVal;
    public int intVal;
}
```

Notice the `@UsesBinding` UDA? This tells the binding system (the `DataBinder` class more specifically) what bindings that the class uses. A cool feature is that controls can 'inherit' the `@UsesBinding` UDAs of their base classes (`UIBase` itself has a few that get inherited by *all* controls as a result.) This removes the need of having to have each control respecify basic bindings.

### The binding

```d
@DataBinding
struct MyControlBinding
{
    @BindingFor("stringVal")
    string someString;

    @BindingFor("intVal")
    @Name("number")
    int someInt;
}
```

First off, bindings must be marked with `@DataBinding` as an enforced coding convention by the system.

Secondly, we specify our two fields `someString` and `someInt`.

Thirdly, we attach the `BindingFor` UDA onto them. Notice how the strings we give the UDA are the same as the names in our `MyControl` class. This is very important, as this tells the data binder what variables to bind together.

Finally, simply to show off the functionality, we attach the `@Name` attribute to the `someInt` field. The way the data binder (or more specifically, the `jasterialise` library) determines what name you use in the SDLang asset file is simple: If the field has an @Name attribute, use the name from that attribute. Otherwise, just use the field's name.

If the `@Name` stuff is confusing, just look at the SDLang we write, and try to match the two together :smile:.

Talking about SDLang... before we can start to use our new control and binding inside an asset file, we must first register it to the data binder, using `DataBinder.registerClass!MyControl`. And voila, that's all you have to do for it to be usable inside an asset file.

### The SDLang asset file

```sdlang
type "UI:view" // Legacy, just here so it works for the time being

UI:view {
    name "Some sexy custom UI"

    // The @Name UDA also works on the control itself.
    // If you don't use one, then you just use the class name as-is.
    // For templated types, an @Name UDA is *heavily* recommended, although still impractical
    MyControl {
        someString "Hey" // 'someString', as in the 'someString' from our binding struct.
        number 69       // Notice how we use the name from the @Name UDA instead of the field's actual name?
    }
}
```

And that's it. Of course the system supports some more advanced feature.

A quick one to go over is, the system supports `Nullable` types. If a binding field is not marked as `Nullable`, then it is assumed to be mandatory, and an exception is thrown if it's missing. However `Nullable` fields are optional.

# Converter Bindings

So, under the hood of everything that the binder does is the borderline arcane `jasterialise` library (I hate it's design/learning curve, but I can't make it better). Which for one means, if you have a good grasp on it's more advanced features, you can actually apply them to your bindings as well (since the UI files work off it's serialiser). 

But an issue arises, it can handle both a built-in D type, and PoD structs. PoD structs will sometimes need tweaking with it's more advanced features to be able to get the syntax you want in the SDLang file, but sometimes you simply *don't have the privilege to change the code a struct* to get it to format how you want.

There's also another possible issue, what if you want to write things like `colour "azure"` instead of having to force the user to manually input a colour? Or what if you want them to be able to do either `colour "rockSalt"` _or_ `colour "#FFFFFF"` without having to resort to boilerplate code inside the control itself?

The solution to this is the converter binding `@ConverterBindingFor`

### @ConverterBindingFor

To start, let's go over the UDA itself and what it's parameters are.

It has two templated parameters, and two runtime/non-template parameters.

`@ConverterBindingFor(ConvertedType, InputType)("Target", &ConverterFunction)`

The `ConvertedType` is the type that is given by the converter function after it's conversion.

The `InputType` is the same type as the field the UDA is attached to. It's an annoying, but required piece of redundancy.

The `"Target"` is exactly the same as the string you give to the `@BindingFor` UDA. It's the name of the variable to bind (target) to.

The `&ConverterFunction` is a pointer to the function that performs the conversion. It's only parameter must be of `InputType`, while it must return a `ConvertedType`.

### Vectors using converter bindings

The issue with using jengine's vectors as-is, is that they aren't configured for a nice-looking syntax, you would have to use something like:

```sdl
myVect {
    Vector!(int, 2) 200 300
}
```

By default, which looks ugly and is annoying to type.

Another example would be something like `RectangleI`:

```sdlang
myRect {
    Rectangle!int {
        size {
            Vector!(int, 2)
            {
                200
                300
            }
        }
        // I won't do 'position', since you get the idea...
    }
}
```

So one thing we can do is to specify a converter binding that takes in an `int[2]`, and then convert that into a vector.

An `int[2]` can simply be written as `myVect 200 300` which is as compact as we're gonna get vectors.

So first, we must of course define our binding:

```d
@DataBinding
struct MyBinding 
{
    @ConverterBinding!(ivec2, int[2])("myVect", &DataConverters.staticArrayToVect!(int, 2))
    int[2] myVect;
}
```

It's quite overbearing to look at, but in the end it provides an easy to use interface for the user, which is pretty important :smile:.

You may have taken notice of the `DataConverters` class. This class contains several helper functions for common conversions.

Now we can define a dummy class for our binding:

```d
@UsesBinding!MyBinding
class MyClass : UIBinding
{
    public ivec2 myVect;
}
```

After registering the class (`DataBinder.registerClass!MyClass`) we can jump into SDLang land:

```sdlang
type "UI:view" // Legacy, just here so it works for the time being

UI:view {
    name "My very advanced view!"
    
    MyClass {
        myVect 200 300
    }
}
```

One data converter of interest is `DataConverters.stringToColour`, which allows the user to either specify the name of one of the generated colours, or one of the various colour string formats that `arsd.color` supports. This gives the user a choice between ease-of-use (named colours) and control (RGB hex strings).

I hope this will start to give you an idea of how easy yet powerful this system becomes, when applied to more complex controls.

However, there are still yet *more* features that the system has to offer.

# Targeted Bindings

So far, our bindings have only been applying to the class that they're attached to. However, there are situations where we may want to customise the fields of a control instead of the control itself.

Take `BasicButton` for example, it has a `RectangleShape` field called `shape`, which serves as the background of the button. It's not too unreasonable to suggest that the user would want to customise this a bit, would it?

First, we need a binding for RectangleShapes. The engine already provides one thankfully:

```d
@DataBinding
struct RectangleShapeBinding
{
    @BindingFor("borderSize")
    Nullable!uint borderSize;

    @ConverterBindingFor!(Colour, string)("borderColour", &DataConverters.stringToColour)
    Nullable!string borderColour;

    @ConverterBindingFor!(Colour, string)("colour", &DataConverters.stringToColour)
    Nullable!string colour;
}
```

Next, we attach it to the `BasicButton` with the `@UsesBinding` UDA, however we can pass it a second template parameter. This parameter is known as the *target* and as the name implies, it tells the data binder what the actual target of the binding is. We want this binding to apply to `BasicButton.shape`, so we literally just pass `BasicButton.shape` as the second parameter.

```d
@UsesBinding!(RectangleShapeBinding, BasicButton.shape)
class BasicButton : UIBase
{
....
}
```

Easy :smile:. Without telling the data binder what to target, it would try to bind things like `RectangleShapeBinding.borderSize` to `BasicButton.borderSize`, which simply doesn't exist. But with the second parameter, it will now try to bind `RectangleShapeBinding.borderSize` to `BasicButton.shape.borderSize`, which *does* exist.

Finally, it does have an affect on how we write our SDLang:

```sdlang
type "UI:view" // Legacy, just here so it works for the time being

UI:view {
    name "My very advanced view!"
    
    BasicButton {
        shape {
            borderSize 2
            borderColour "#FF9944"
        }
    }
}
```

In case it was not clear, because we target `BasicButton.**shape**`, we have to make a sub-object called `shape` in order for the binding to be recognised. A fun fact is that the `@Name` UDA can actually be applied to target fields like `BasicButton.shape`. In fact, the base class `UITextInputBase` does it for it's `textObject` and `cursorObject` fields, which are changed so that the `Object` part is removed.

[Properties](ui-property) are also fully supported as targets.

# Disabling binding fields

Let's bring `BasicButton` back into the spotlight. It has a field called `baseColour`, which it uses to change the colour of it's `shape` field depending on whether the mouse is over it or not, whether it's being clicked, etc.

An issue is, imagine the `baseColour` is set to white, but the shape's colour is set to black (via an asset file or something). Because of how the button's logic works, it will end up turning the shape's colour white, which can cause confusion and to the uneducated will look like a bug!

So, there are two ways around this:

1.  Create a gimped version of RectangleShapeBinding that doesn't allow the user to change the fillColour.
2.  Create a feature that lets certain controls disable certain fields of a binding.

The issue with the first point comes from code duplication (and maintenance in case the type gains more fields that can be exposed), and the fact that in all other places the user will expect to be able to set the colour, and when attempting so will simply get the error "'shape' has an unused tag called 'colour'" (or something, basically it's not descriptive).

The second issue fixes both points.

First, we can keep using the same binding without having to duplicate, and maintain a separate one.

Second, when the binder sees the disabled field, it can provide an error message to the user that's more descriptive. In fact, we give the error message directly via the UDA.

Talking about the UDA, let's actually have a look at it:

`@DisableBinding!(SomeBinding.field, "target", "Error")`

`SomeBinding.field` is the field to disable.

`"target"` is the target field to disable the binding for. (example just a bit below)

`"Error"` is the error message we show the user if they try to use the disabled field.

So, `BasicButton` will want to disable `RectangleShapeBinding.colour` for it's `shape` field.

One thing I would like to note quick, the name of the target field has to be given a string due to a bug/design flaw of D, that disallows me to have both `RectangleShapeBinding.colour` and `BasicButton.shape` in a single instantiation. It's annoying and inconsistent, I know, but I literally have no choice.

To do this, we simply do:

```d
@UsesBinding!(RectangleShapeBinding, BasicButton.shape)
@DisableBinding!(RectangleShapeBinding.colour, "shape", "For BasicButtons, the 'BasicButton.baseColour' property should be used over 'BasicButton.shape.colour'")
class BasicButton : UIBase
{
....
}
```

The `@UsesBinding` UDA tells the binder to use the `RectangleShapeBinding` for `BasicButton.shape`.

While the `@DisableBinding` UDA says, "Don't let the user use RectangleShapeBinding.colour for BasicButton.shape, and if they do, show them that long-ass error message".

Here's an example of the error message:

![image](uploads/19b8080257e373b1bdef6ef3676ed115/image.png)

Multiple fields can be disabled as needed.

# Control templates

Templates are an interesting, yet partially annoying feature.

When created from an asset file (which they should be done, as doing it via code is quite annoying) there's a few properties to templated controls:

*  Templates are global, which means that a template specified in `ui_a.sdl` can be used by `ui_b.sdl`. You just have to make sure the `ui_a` is loaded first. This also means control templates *must* have unique names.

*  Special support is added so that it doesn't matter where a template is defined in the file. So for example, you can start off with a GridContainer that then has a few CustomButtons, and then below that GridContainer you actually define the CustomButton template.

*  Templates of templates are currently not supported.

The obvious positive to templates, is that you can make a bunch of controls that look and format the same way without having to copy-paste their code constantly. It also means only one place has to be updated for it to affect all instances of the template.

Enough faff, time to make a template:

```
type "UI:view" // Legacy, just here so it works for the time being

UI:view {
    name "My very templated view!"
    
    template:MyButton {
        BasicButton {
            shape {
                borderSize 2
                borderColour "#FF9944"
            }
            baseColour "azure"
            text {
                charSize 20
            }
        }
    }

    MyButton {
        text {
            text "Texty text"
        }
    }
}
```

So, you first define a template by using the format `"template:MyTemplateName"`.

Then inside that, you define a control just like you normally would.

Then you can just use the name of that template like a normal control, and can customise it as if it were simply the non-templated control.

### Creating an instance of a template from code

One use case of templates is to provide an easy-to-configure template for auto-generated controls, so naturally it's pretty easy to create a control from a template in code:

```d
auto myButton = DataBinder.factoryTemplate!BasicButton("MyButton");
```

One important thing to notice, the reason we pass `BasicButton` as a template parameter, is because the control template's base is `BasicButton`.

The template system is easy to use, excluding the few cracks with it's implementation, and will work for literally anything that isn't also a template (including containers, which can be useful for grids!).

# Properties

UIBase allows code to attach any kind of value as a property to it. The data binding system has support for this.

Take GridContainer for an example, it needs to make use of these properties to allow it to keep track of what grid slots it's children take up. (e.g. `GridContainer.SetGridSlot`)

So, in SDLang land, properties can be defined by using the following naming format `property:[MyPropName]`. *Any* kind of valid SDLang can be given to a property, as it will all get stored as an `ArchiveObject` property when added to the control.

But we face an issue, take the following SDLang:

```sdlang
type "UI:view" // Legacy, just here so it works for the time being

UI:view {
    name "Props to the binding system's props"

    GridContainer {
        rows {
            Definition {
                type "Pixels"
                amount 200
            }
        }

        BasicButton {
            property:GridSlot 0 0
            property:GridSlotSpan 1 2
        }
    }
}
```

While it's easy enough to write code to convert the `GridSlot` and `GridSlotSpan` properties from an `ArchiveObject` into `uvec2`, that's horribly inconvinient and we can do better!

To start off, we need to define a binding like we normally would, except there's some extra changes that need to be made to it:

```d
@DataBinding
@Name(PROPERTY_OBJECT_NAME)
struct VectorProperty(T, size_t N)
{
    @ConverterBindingFor!(Vector!(T, N), T[N])(PROPERTY_BIND_TARGET, &DataConverters.staticArrayToVect!(T, N))
    @MainValue
    T[N] value;
}
```

`@DataBinding` we know about.

`@Name(PROPERTY_OBJECT_NAME)` is important. Because of some *quirks* with the serialiser, properties need be set a well-known name (`PROPERTY_OBJECT_NAME`) for certain things to work. In the future I will be looking to remove the need for this.

You may notice the binding is a template. This is perfectly valid (especially so since we use `@Name`), and means we can reuse this binding for any kind of vector.

As for the `ConverterBinding`, most of it is normal except it targets `PROPERTY_BIND_TARGET`. Again, this is due to some quirks that need to be worked around. I'll also look into removing this so there's little to no distinction between a property binding and a normal binding (though there will be a restriction that property bindings may only have a single field).

`@MainValue` is mostly needed due to laziness. It's just an easy way for the data binder to know that **this** is the property value.

Afterwards, we can attach a property binding to a control using the `@ChildProperty` UDA.

```d
@ChildProperty!("GridSlot",     VectorProperty!(uint, 2))
@ChildProperty!("GridSlotSpan", VectorProperty!(uint, 2))
class GridContainer : UIBase
```

This tells the DataBinder, that when any of the container's direct children contain a property called "GridSlot" and/or "GridSlotSpan", that the properties should go through the `VectorProperty` binding which will convert it to the final type, which is a `uvec2`.

So, to recap, since this overly convoluted:

* In SDLang, we can attach any random property to a control, in this example we will use `property:GridSlot 0 0`. We will also assume that the control we give this property to is a direct child of a `GridContainer`.
* Initially, this property is added as an `ArchiveObject` as that's the only safe option for the asset loader.
* Further along the loading process, the data binder will go over all of the `GridContainer`'s direct children to sort out all of their properties.
* It finds our child control, sees the `property:GridSlot` property, and matches it to the `@ChildProperty!("GridSlot", VectorProperty!(uint, 2))` we attached to the `GridContainer`.
* It will then take the ArchiveObject version of the property and bind/deserialise it to the `VectorProperty`.
* The data binder will then take the field marked as `@MainValue` (we'll call this `Val`).
* The data binder removes the `ArchiveObject` version of the property from the control.
* The data binder then readds the property, but using `Val` as the value, instead of an `ArchiveObject`.
* This then means we can access the control as `myControl.getProperty!uvec2("GridSlot")`, instead of `myControl.getProperty!ArchiveObject("GridSlot")`, fully parsed, error checked, and ready to go, saving us the hassle ourselves.

# Metadata

This is a simple concept. Metadata can be defined exactly the same way as a property, except that their names start with `metadata:` instead of `property:`.

Usually, the binding system will throw an exception for any unused tags (to avoid typos/tags that do literally nothing). However, the system will *completely* ignore metadata tags, allowing you to put in whatever data you want.

Now, the reason *why* you would use metadata tags is simply for external tooling. For example, JEngine's UI Editor supports the `metadata:templateFile` piece of metadata, which will tell it to load up another file purely to read in it's templates (since the current UI being modified might be using a template from another file).