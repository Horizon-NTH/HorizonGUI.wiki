# SoundPlayerManager

### Overview

The `SoundPlayerManager` class, located in the `hgui` namespace, provides a convenient way to
manage [`SoundPlayers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) in your graphical application.
The class can be found inside the header file [`SoundPlayerManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SoundPlayerManager.h).

### Member Functions

- `std::shared_ptr<kernel::SoundPlayer> create(const std::shared_ptr<kernel::Audio>& audio)`: 
    Creates a new [`SoundPlayer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) by specifying an [`Audio`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio) object.

### Example Usage

```c++
#include <hgui/header/SoundPlayerManager.h>

{ // Example Usage of SoundPlayerManager
    std::shared_ptr<hgui::kernel::Audio> audio = /* initialize Audio object */;
    std::shared_ptr<hgui::kernel::SoundPlayer> customSoundPlayer = hgui::SoundPlayerManager::create(audio);

    // Use the sound player as needed
    customSoundPlayer->play(); // Play audio track
    // (Play, pause, or stop the audio here)
} // Here the custom sound player is destroyed and the audio track is automatically stopped
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom sound player with the `SoundPlayerManager` class.
