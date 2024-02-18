# SoundPlayer

The `SoundPlayer` class in the `hgui::kernel` namespace is designed for playing audio data. 
It is closely associated with the [`Audio`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio) class. This class utilizes the [OpenAL-Soft](https://github.com/kcat/openal-soft?tab=readme-ov-file) library for 
audio playback. The class can be found in the header file [`SoundPlayer.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SoundPlayer.h).

## Constructors

- `explicit SoundPlayer(const std::shared_ptr<Audio>& audio)`: Constructs a `SoundPlayer` object by specifying an [`Audio`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio) object.

## Member Functions

- `void play() const`: Initiates playback of the associated [audio](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio).

- `void pause() const`: Pauses the audio playback.

- `void stop() const`: Stops the audio playback.

- `void loop() const`: Sets the audio to loop continuously.

- `void stop_loop() const`: Stops the continuous loop playback.

- `bool is_playing() const`: Checks if the audio is currently playing.

- `bool is_looping() const`: Checks if the audio is set to loop.

- `void set_volume(float volume) const`: Sets the volume of the audio playback. The volume is ranged between `0` and `1`.

- `float get_volume() const`: Retrieves the current volume of the audio playback.

## Example Usage

```c++
#include <hgui/header/SoundPlayer.h>

// Example Usage of SoundPlayer class
std::shared_ptr<hgui::kernel::Audio> audio = /* initialize Audio object */;
hgui::kernel::SoundPlayer soundPlayer(audio);

// Play the audio
soundPlayer.play();

// Pause the audio
soundPlayer.pause();

// Stop the audio
soundPlayer.stop();

// Set the audio to loop
soundPlayer.loop();

// Stop the continuous loop playback
soundPlayer.stop_loop();

// Check if the audio is playing
bool isPlaying = soundPlayer.is_playing();

// Check if the audio is set to loop
bool isLooping = soundPlayer.is_looping();

// Set the volume of the audio playback
soundPlayer.set_volume(0.8f);

// Get the current volume of the audio playback
float currentVolume = soundPlayer.get_volume();
```

> **Note**: In the "Example Usage" section, we demonstrate how to create a `SoundPlayer` object 
    using an [`Audio`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Audio) object, and perform various operations 
    such as playing, pausing, stopping, setting loop, checking status, and adjusting volume. 
    Replace `/* initialize Audio object */` with the actual initialization of your `Audio` object.