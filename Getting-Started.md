#Getting Started
To create any basic docking mechanism, you'll need:
- an IBasicDocker instance,
- a root IContainer instance, and
- a set of IPanels to add to IContainers which are part of the IBasicDocker instance

This might sound complicated, but it's rather easy to get set up. A default configuration is already supplied in AIRDock by defaults; they are:
- AIRDock - This is the default IBasicDocker and the ICustomizableDocker (more on that later) implementation class. This handles the docking mechanism out of the box.
- DefaultContainer - This is the default IContainer implementation.
- DefaultPanel - This is the default IPanel implementation.

Let's assume the document class is `DockingTest.as`. You should have the following (boilerplate) code:

```
package
{
    import flash.display.Sprite;
    public class DockingTest extends Sprite
    {
        public function DockingTest() { }
    }
}
```

First, create an ICustomizableDocker member variable; this will hold the AIRDock instance (let's call it _docker_). To initialize the AIRDock instance, it is recommended not to create it via the `new()` operator; the static function `create()` is available to create an AIRDock instance from a supplied DockConfig class. This configures the AIRDock instance before any docking occurs. If an instance is created via `new()`, no error is thrown, but you _may_ run into errors or other undefined behavior at runtime.

Since we're going with the defaults, we can just use the default DockConfig available to us in the `DockDefaults` class; (the `DockDefaults` class is an enumeration class which provides defaults for every parameter for a Docker instance) this is located in the package `airdock.enums` - we'll call `DockDefaults.createDefaultOptions()`, which returns a DockConfig with the default configuration. Note that this requires one parameter, and that's the main instance (of type `DisplayObjectContainer` which will be receiving the dock events. (Advanced users can listen to, and cancel, these events if required.)

****IMPORTANT! Under the hood, the main instance which is supplied in the `createDefaultOptions()` method is required for capturing the native drag events which occur while a drag-dock operation is taking place. As a result, it is advised that you choose a `DisplayObjectContainer` instance _which never disappears from the stage_. Most often, the main instance passed _is_ the stage itself, and that should usually be fine, with a caveat: The stage's `nativeWindow` should never become invisible. It can be transparent, but if it is hidden, or has its `visible` property set to `false`, then a few functions - such as dragging a container - may malfunction (the window of the container, when docked, will most likely end up in random positions, away from the mouse pointer).

In short: Pass the stage as the `DisplayObjectContainer` for the `createDefaultOptions()` method, and you should be fine, provided you don't hide the window.****

You should have the following code so far:

```
package
{
    import airdock.AIRDock;
    import airdock.enums.DockDefaults;
    import flash.display.Sprite;
    public class DockingTest extends Sprite
    {
        private var docker:ICustomizableDocker;
        public function DockingTest() {
            docker = AIRDock.create(DockDefaults.createDefaultOptions(stage));
        }
    }
}
```
