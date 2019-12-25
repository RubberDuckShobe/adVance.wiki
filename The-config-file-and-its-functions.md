# The config file and its functions

## Where is it and what is it for?
The config file will be generated on the first launch after installing/updating adVance. It's located in the UserData folder, which is in the same folder as ``V.exe``, the game's executable. For a normal Steam install of the game at the default library location, this would mean the config is located at ``C:\Program Files (x86)\Steam\steamapps\common\V\UserData\adVance.ini``.

## What does what?
``FrameRateCap``
- Integer
- Default value: ``300``
- ``FrameRateCap`` is the custom target frame rate the game should be set to.

``UseCustomResolution``
- Boolean
- Default value: ``False``
- ``UseCustomResolution`` controls whether a custom resolution should be used or not.

``CustomResolutionWidth``
- Integer
- Default value: ``1920``
- ``CustomResolutionWidth`` is the width of the custom resolution to use.

``CustomResolutionHeight``
- Integer
- Default value: ``1080``
- ``CustomResolutionHeight`` is the height of the custom resolution to use.

``CustomResolutionFullscreen``
- Boolean
- Default value: ``True``
- ``UseCustomFullscreen`` defines if the game should run in full screen with the custom resolution.

``RazerChromaMode = default``
- String
- Default value: ``default``
- ``RazerChromaMode`` defines the mode of Razer Chroma lighting to use. Can only be ``default`` or ``colorful``, anything else will just make it revert to ``default``.

``VSyncCount``
- Integer
- Default value: ``0``
- ``VSyncCount`` defines the amount of VSync to use. Has to be an integer from ``-1`` to ``4``.