# Getting Started
Any basic docking mechanism makes use of the following:
- `IBasicDocker` - This handles most of the docking operations;
- `IPanel`s - These are the panels which are to be docked, and
- `IContainer`s - These hold the panels which are to be docked.

A default configuration is already supplied in AIRDock by defaults; they are:
- AIRDock - This is the default `IBasicDocker` and the `ICustomizableDocker` (more on that later) implementation class. 
- DefaultContainer - This is the default `IContainer` implementation.
- DefaultPanel - This is the default `IPanel` implementation.

## A Simple Docking Test
At the end of this, you should have 3 default panels on the screen, each which can be docked to each others' windows by clicking and dragging on their bottom bars.

### Step 1 - Setting up the `AIRDock` instance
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

First, create an `ICustomizableDocker` member variable; this will hold the AIRDock instance (let's call it _docker_). To initialize the AIRDock instance, it is recommended not to create it via the `new()` operator; the static function `create()` is available to create an AIRDock instance from a supplied `DockConfig` instance. This configures the AIRDock instance before any docking occurs. If an instance is created via `new()`, no error is thrown, but you _may_ run into errors or other undefined behavior at runtime.

Since we're going with the defaults, we can just use the default DockConfig available to us in the `DockDefaults` class; (the `DockDefaults` class is an enumeration class which provides defaults for every parameter for a Docker instance) this is located in the package `airdock.enums` - we'll call `DockDefaults.createDefaultOptions()`, which returns a DockConfig with the default configuration. Note that this requires one parameter, and that's the main instance (of type `DisplayObjectContainer` which will be receiving the dock events. (Advanced users can listen to, and cancel, these events if required.)

**IMPORTANT! Under the hood, the main instance which is supplied in the `createDefaultOptions()` method is required for capturing the native drag events which occur while a drag-dock operation is taking place. As a result, it is advised that you choose a `DisplayObjectContainer` instance _which never disappears from the stage_. Most often, the main instance passed _is_ the stage itself, and that should usually be fine, with a caveat: The stage's `nativeWindow` should never become invisible. It can be transparent, but if it is hidden, or has its `visible` property set to `false`, then a few functions - such as dragging a container - may malfunction (the window of the container, when docked, will most likely end up in random positions, away from the mouse pointer).**

(In short: Pass the stage as the `DisplayObjectContainer` for the `createDefaultOptions()` method, and you should be fine, provided you don't hide the window.)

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

### Step 2: Creating a Root Container
A bit of background is required here for this part. Before a panel can be recognized as part of the `IBasicDocker` instance, the `setupPanel()` method of the IBasicDocker instance has to be called on it. At this point, the panel is considered _local_ to the IBasicDocker instance (local and non-local/foreign panels and containers are discussed in another topic); a `NativeWindow` and an `IContainer` instance are created for it, and the container is referred to as its _parked_ container. It's referred to as a _parked_ container because it never leaves the stage of the panel's auto-created window; when a panel is part of its parked container, or any other panel's parked container, it's said to be _docked_. When it's not part of any parked container (not even foreign parked containers), then it's said to be _integrated_.

A root container, hence, is just a non-parked container created by the user, onto which the panels appear _if_ the user wants them to appear. In other words, you can skip this step if you don't want the panels to appear anywhere else except their own parked containers. However, for this tutorial we'd like to display them on the main window's stage, so we'll create a root container which will then be added to the stage.

A `ContainerConfig` instance is needed to create a container - this is because the `IContainerFactory` instance of the `IBasicDocker` accepts a `ContainerConfig` instance, which it uses in order to initialize a container. Since we're going with the defaults, and we're only going to create `DefaultContainer`s, these need nothing except the width and the height of the container at the time of its initialization. Since the default `IContainerFactory` instance produces `DefaultContainer`s, no extra effort is required - simply call the `createContainer()` method of the `IBasicDocker` instance from earlier, and pass in the container configuration.

After calling the `createContainer()` method, a reference to the new container is returned. Store that in a variable (e.g. `rootContainer`); add this to the stage. (Note: You can't add `IContainer`s to the stage directly; a cast to `DisplayObject` is required.)

You should have something like this:
```
package
{
    import airdock.AIRDock;
    import airdock.enums.DockDefaults;
    import airdock.config.ContainerConfig;
    import flash.display.Sprite;
    public class DockingTest extends Sprite
    {
        private var docker:ICustomizableDocker;
        public function DockingTest()
        {
            var config:ContainerConfig;
            var rootContainer:IContainer;
            
            docker = AIRDock.create(DockDefaults.createDefaultOptions(stage));
            config = new ContainerConfig();
            config.width = config.height = 400;    //a 400x400 container
            rootContainer = docker.createContainer(config);
            stage.addChild(rootContainer as DisplayObject);
        }
    }
}
```

### Step 3: Adding the Panels
So far, we've set up the `IBasicDocker` instance, and created a root container which was added to the stage. It still looks quite empty, though - let's solve that by adding some _panels_.