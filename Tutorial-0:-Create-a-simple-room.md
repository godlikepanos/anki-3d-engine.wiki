This tutorial describes the process of creating a simple room in blender and exporting it to AnKi's native formats. How to actually open and move around the scene is covered by a more advanced tutorial.

In most cases the process of creating a scene for AnKi is the following:
* Create the scene in blender
* Export the scene to COLLADA (.dae)
* Use AnKi's _ankisceneimpl_ tool to convert the exported COLLADA file to AnKi formats (this step will create materials, meshes, models and the scene graph)

# Preparation

Before trying to export anything from blender you will have to apply a patch with AnKi specific extensions to blender's source tree and build it from source. COLLADA format doesn't support all that is required for AnKi and that's a reason for extending blender's functionality. To apply the patch:

	cd path/to/blender_source
	patch -p1 -i path/to/anki/tools/blender_anki_additions.patch

Then build blender using the instructions provided by the blender community.

By default AnKi doesn't build any of the tools. So the second step is to add to your cmake build line -DANKI_BUILT_TOOLS=ON.

# Creating a scene in blender

Before creating a scene there are some things that you need to remember:
* All meshes should have UV coorinates. And I mean all (including visibility primitives)
* The AnKi's visibility tests are performed using portals/sectors. The objects that are not inside any sector will not be rendered. For that reason you will have to have at least one sector in your scene.

TODO: Add video

# Converting the .dae to AnKi formats

## Resource management theory

This section describes some internal AnKi's concepts. You can skip it if it's too technical.

Before trying to convert a .dae to an AnKi scene it's essential to understand the way resource management works in AnKi. AnKi loads (almost) all files from archives (extension is .ankizip) or plain directories. This is a common approach for most game engines out there. 

The subsystem that governs all resource management is called ResourceManager. The ResourceManager will have to become aware of the archives and/or the directories a project will load it's data from. That will require modifying the option named "dataPaths" in the Config by adding the archives and/or the directories separating them by a colon. For example: 

	config.set("dataPaths", "/path/to/archive0.ankizip:/path/to/archive1.ankizip:/path/to/a/directory");

To load a resource other subsytems (or other resources) will have to invoke the ResourceManager::loadResource(filename, ...) method. The filename argument is a relative path inside one of the archives or directories. For example:

	resourceManager.loadResource("relative/path/to/blah.ext", ...);

First the ResourceManager will try to see if this file exits:

	/path/to/archive0.ankizip/relative/path/to/blah.ext

If it is it will load it. If not it will move to the next archive or directory:

	/path/to/archive1.ankizip/relative/path/to/blah.ext

And so on until it finds the file or fail.

So what you need to remember is two things:
* The "dataPaths" Config options holds the paths to archives or directories
* The engine understands *relative* paths and those paths get translated to real paths transparently

## Using the AnKi exporter tool

There is a command line tool named ankisceneimp that converts a .dae to an AnKi scene. To use it:

	ankisceneimp path/to/simple_scene.dae path/to/simple_scene -rpath simple_scene

This line will convert the .dae to various files and it will store them inside path/to/simple_scene. The argument -rpath denotes the relative path mentioned in the previous section. 

All resources will now have the simple_scene as their relative path. The only thing that remains is to add the path/to to the Config:

	config.set("dataPaths", "<other paths>:path/to");

Now the engine will try to load the paths from "path/to".