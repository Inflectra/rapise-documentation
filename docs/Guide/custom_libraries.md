# Custom Libraries

## Purpose

If your application doesn't work with the predefined [Recording Libraries](recording_library.md), you can create your own.

## Usage

Your library can provide **Basic**, **Advanced**, or **Full** support for your application. Basic support allows you to define a global object with common functionality. Advanced support enables you to [Learn](object_learning.md) application-specific object types, [write test scripts](scripting.md), and [Playback](playback.md) your scripts. Full support also allows you to [Record](recording.md).

Create your library using the `Create... > User Lib...` menu.

![create lib](./img/tutorial_custom_library_create_userlib.png)

## Loading and Dependencies

A library is described by a `.jslib` file (for example, `LibUser.jslib`) that calls `SeSRegisterLibrary`. Two properties of this definition control how the library is loaded:

*   `autoload`: if `true`, Rapise loads the library in every test, without selecting it in the [libraries dialog](change_the_libraries_being_use.md). During recording, a library with `recording: false` is not loaded automatically.
*   `dependencies`: a comma-separated list of the libraries that this library needs, for example `dependencies: "Web"`. When Rapise loads the library, it loads the libraries from this list as well.

In Rapise 9.2 and later, the dependencies of an autoload library are loaded automatically too. You no longer need to call `SeSLoadLibrary` from the `libinit` function of your library to load them.

## Basic Support

Define one or more application-specific [Global Objects](../Guide/global_objects.md).

## Advanced Support

**Add a Matcher Rule** to the library for every object type in your application. The `SeSMatcherRule` includes information to identify the object and a set of behaviors.

```javascript
var *yourApplicationRule* = new SeSMatcherRule(
{
    object_type: "*yourAppObject*",
    classname: "*yourAppFrame*", // You can use a [regular expression](regular_expressions.md) here
    behavior: [*yourAppBehavior*]
})
```

**Override Actions**: Override actions in **yourAppBehavior** (above). The action definitions you provide will be used during [Playback](playback.md). Overriding actions does not affect recording.

```javascript
var HTMLFirefoxBehavior =
{
    actions: [{
        actionName: "Click",
        DoAction: function(){}
    },
    {
        actionName: "SetText",
        DoAction: function(/**string*/ txt){}
    }]
 }
```

## Full Support

**Enable Recording**: You can enable recording in two ways. If your application notifies the Accessibility Events interface about application events, you can override events in the **behavior** section of `SeSMatcherRule`:

```javascript
var newBehavior = {
    actions: [{/*section deleted for brevity*/}],
    events:
    {
        OnSelect: function(/**SeSObject*/ param, /*boolean*/ badd)
        {
            /*...*/
        },
        OnSelectAdd: function(/**SeSObject*/ param, /**boolean*/ badd)
        {
            /*...*/
        }
     }
}

var newRule = new SeSMatcherRule({
    object_type: "someType",
    role: "someRole",
    behavior: [newBehavior],
 })
```

Otherwise, you will have to implement **Custom Recording**.

**Custom Recording**: With custom recording, it is the library's responsibility to:

- detect user actions in the application, and
- call **RegisterAction**() (which writes the action to the script).

## See Also

- [Tutorial: Custom Library](tutorial_custom_library.md)

- [Another Example of Creating a Custom Library](https://www.inflectra.com/Ideas/Entry/techtuesday-automated-testing-of-complex-web-ui-co-479.aspx)

- To see which actions and events can be overridden, see **SeSBehavior.js** (in the Rapise [Engine)](customizable_engine.md).
  
- Check the **C:\Program Files(x86)\Inflectra\Rapise\Engine\Lib** directory for examples of Rapise core libraries.

- You can alter the behavior of an action without creating an entire library. See the [Actions](actions.md) section for more details.