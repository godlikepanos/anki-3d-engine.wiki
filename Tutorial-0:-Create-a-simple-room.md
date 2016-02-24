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

By default AnKi doesn't build any of the tools. In order to build _ankisceneimpl_ you will have to add -DANKI_BUILT_TOOLS=ON to your cmake build line.

# Creating a scene in blender

Before creating a scene there are some things that you need to remember:
* All meshes should have UV coorinates. And I mean all (including visibility primitives)
* The AnKi's visibility tests are performed using portals/sectors. The objects that are not inside any sector will not be rendered. For that reason you will have to have at least one sector in your scene.

TODO: Add video

# Converting the .dae to AnKi formats

TODO