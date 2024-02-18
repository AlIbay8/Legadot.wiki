# Requirements
* Godot 4.1 or above

# Installation
### Install via addons folder
1. Clone or download this repo 
2. Copy the `addons/legadot` folder into your project's root directory.
3. In your Godot project, go to `Project -> Project Settings -> Plugins`
4. Click the **Enable** toggle next to Legadot if it is not already enabled.
### Install via Godot Asset Library
* Coming soon

# Usage
### Add an LdStreamPlayer node to your scene
1. In the Scene tab, click on the `+ (Add Child Node)` button.
2. Scroll to the `LdStreamPlayer` node.
3. **(Optional)** If you want 2D positional audio, expand the LdStreamPlayer class and choose LdStreamPlayer2D
4. **(Optional)** If you want 3D positional audio, expand the LdStreamPlayer class and choose LdStreamPlayer3D
5. Double click on the desired LdStreamPlayer node to add it to the scene tree.

### Add an LdPlaylistData to the LdStreamPlayer node
1. Select your LdStreamPlayer node in the scene tree.
2. In the Inspector, select the `<empty>` value of the `Playlist Data` field.
3. If you already have an existing Legadot Playlist (LdPlaylistData), choose `Load` or `Quick Load` and select your LdPlaylistData's resource file.
4. If you do not already have an existing Legadot Playlist, choose `New LdPlaylistData` and construct your Playlist through the Inspector.

### Create a Playlist
* To create an LdPlaylistData resource file, choose `New LdPlaylistData` in the LdStreamPlayer's Inspector and save it as a resource file
* Alternatively, right-click in your desired directory, choose `+ Create New -> Resource`, and double-click `LdPlaylistData`
* To populate the Playlist with LdStreams and more, please refer to Constructing a Playlist