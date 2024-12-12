> **We mnie jest dwu ludzi, jeden zupełnie rozsądny, drugi wariat. Który zaś zwycięży?**

## Configuring MCamera

### Overview
There are numerous methods that can be used to modify the initial state of the camera. On this page we'll discuss them all and then I'll show you how to use them correctly.

### Available Methods
- `func setCameraOutputType(_ cameraOutputType: CameraOutputType) -> Self`
    - Changes the initial camera output type.
- `func setCameraPosition(_ cameraPosition: CameraPosition) -> Self`
    - Changes the initial camera position.
    - If the selected camera position is not available, the camera will not be changed.
- `func setAudioAvailability(_ isAvailable: Bool) -> Self`
    - Definies whether the audio source is available.
    - If disabled, the camera will not record audio, and will not ask for permission to access the microphone.


### Step-by-Step Guide


### See also
- [Integrating MCamera](Integration)
- [Customising MCamera Screens](Customizing-MCamera-Screens)