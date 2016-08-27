Create a python script that takes a number of images and produces a texture atlas.

The input is:
- a number of images in png or tga format. These images are either RGBA or RGB. 
- a margin (in pixels) that defines the min distance of a sub image between other sub images and between the border of the atlas

The output is:
- the atlas image in png 
- and an XML file with spatial information about the images

Errors:
- The sub image count should be more than one
- All sub images should have the same format
- The atlas texture should be power of 2

Command line arguments of the tool:
- -i: The input images separated by :
- -o: The path to the atlas output
- -m: The margin

For example, calling:

create_tex_atlas.py -i /path/to/first.png:/path/to/second.png -o /path/to/atlas.png -m 10

will spit an atlas.png and an atlas.xml

The atlas.xml has the following format:

    <textureAtlas>
        <texture>atlas.png</texture>
        <subTextures>
            <subTexture>
                <name>first.png</name>
                <uv>X Y Z W</uv>
            </subTexture>
            <subTexture>
                <name>second.png</name>
                <uv>X Y Z W</uv>
            </subTexture>
        </subTextures>
    </textureAtlas>

Algorithms for placing the sub textures can be found (among other places) here: http://clb.demon.fi/files/RectangleBinPack.pdf