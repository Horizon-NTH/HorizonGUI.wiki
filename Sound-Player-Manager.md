# SoundPlayerManager

The `SoundPlayerManager` class, located in the `hgui` namespace, provides a convenient way to
manage [`SoundPlayers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) in your graphical application. It can operate in both DYNAMIC and STATIC modes, 
allowing for dynamic sound player generation or the creation of sound players with unique identifiers 
that are stored permanently.

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The DYNAMIC `SoundPlayerManager` allows you to create [`SoundPlayer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) on-the-fly and use them as needed. 
These sound players are not stored permanently and are the responsibility of the user to manage. 
The class can be found inside the header file [`SoundPlayerManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SoundPlayerManager.h).

### Member Functions

- `std::shared_ptr<kernel::SoundPlayer> create(const std::shared_ptr<kernel::Audio>& audio)`: 
    Creates a new [`SoundPlayer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) by specifying an [`Audio`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio) object.

### Example Usage

```c++
#include <hgui/header/SoundPlayerManager.h>

{ // Example Usage of SoundPlayerManager (DYNAMIC)
    std::shared_ptr<hgui::kernel::Audio> audio = /* initialize Audio object */;
    std::shared_ptr<hgui::kernel::SoundPlayer> customSoundPlayer = hgui::SoundPlayerManager::create(audio);

    // Use the sound player as needed
    customSoundPlayer->play(); // Play audio track
    // (Play, pause, or stop the audio here)
} // Here the custom sound player is destroyed and the audio track is automatically stopped
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom sound player with the `SoundPlayerManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The STATIC `SoundPlayerManager` enables you to create [`SoundPlayer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) with unique identifiers stored 
inside the class. These sound players are permanent until the user calls the appropriate function to delete them. 
The class can be found inside the header file [`SoundPlayerManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SoundPlayerManager.h).

### Member Functions

- `std::shared_ptr<kernel::SoundPlayer>& create(const std::string& soundPlayerID, 
    const std::shared_ptr<kernel::Audio>& audio)`: Creates a new 
    [`SoundPlayer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) with a unique identifier, 
    specifying an [`Audio`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio) object.

- `std::shared_ptr<kernel::SoundPlayer>& get(const std::string& soundPlayerID)`: 
    Retrieves the [`SoundPlayer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) associated with the provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& soundPlayerID)`: Destroys the 
    [`SoundPlayers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) associated with the provided 
    unique identifiers or clears all created [`SoundPlayers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sound-Player) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/SoundPlayerManager.h>

// Example Usage of SoundPlayerManager (STATIC)
std::shared_ptr<hgui::kernel::Audio> audio = /* initialize Audio object */;
const std::string customSoundPlayerID = "my_custom_sound_player";
{
    std::shared_ptr<hgui::kernel::SoundPlayer>& myCustomSoundPlayer = hgui::SoundPlayerManager::create(customSoundPlayerID, audio);
} // Here only the shared_ptr is destroyed, but not the SoundPlayer

{ // You can then retrieve and use the custom sound player later
    std::shared_ptr<hgui::kernel::SoundPlayer>& retrievedCustomSoundPlayer = hgui::SoundPlayerManager::get(customSoundPlayerID);
    // Use the custom sound player as needed

    // (Play, pause, or stop the audio here)
    retrievedCustomSoundPlayer->play(); // Play the audio track

    // Destroy or clear sound players as needed
    hgui::SoundPlayerManager::destroy({ customSoundPlayerID }); // Here the custom sound player is destroyed and the audio track is automatically stoppped
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom sound player with a unique identifier, 
    retrieve the custom sound player later using the identifier, and interact with it. The STATIC `SoundPlayerManager` 
    allows you to manage sound players with ease for various audio playback purposes.