# How the game boots

The first Godot scene is the RegionView scene. Its main node is a Boot node, which loads the game config and data. The RegionView node itself is a child of this Boot node, so it only loads after the global config has been loaded. The RegionView node loads the region config, the cities' info and thumbnails, and starts playing the music.