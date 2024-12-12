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

- `func setZoomFactor(_ zoomFactor: CGFloat) -> Self`
    - Changes the initial camera zoom level.
    - If the zoom factor is out of bounds, it will be set to the closest available value.

- `func setFlashMode(_ flashMode: CameraFlashMode) -> Self`
    - Changes the initial camera flash mode.
    - If the selected flash mode is not available, the flash mode will not be changed.

- `func setLightMode(_ lightMode: CameraLightMode) -> Self`
    - Changes the initial light (torch / flashlight) mode.
    - If the selected light mode is not available, the light mode will not be changed.

- `func setResolution(_ resolution: AVCaptureSession.Preset) -> Self`
    - Changes the initial camera resolution.
    - Changing the resolution may affect the maximum frame rate that can be set.

- `func setFrameRate(_ frameRate: Int32) -> Self`
    - Changes the initial camera frame rate.
    - Depending on the resolution of the camera and the current specifications of the device, there are some restrictions on the frame rate that can be set.
     If you set a frame rate that exceeds the camera's capabilities, the library will automatically set the closest possible value and show you which value has been set.

- `func setCameraExposureDuration(_ duration: CMTime) -> Self`
    - 

- `func setCameraTargetBias(_ targetBias: Float) -> Self`
    - 

- `func setCameraISO(_ iso: Float) -> Self`
    - 

- `func setCameraExposureMode(_ exposureMode: AVCaptureDevice.ExposureMode) -> Self`
    - 

- `func setCameraHDRMode(_ hdrMode: CameraHDRMode) -> Self`
    - 

- `func setCameraFilters(_ filters: [CIFilter]) -> Self`
    - 

- `func setMirrorOutput(_ shouldMirror: Bool) -> Self`
    - 

- `func setGridVisibility(_ shouldShowGrid: Bool) -> Self`
    - 

- `func setFocusImage(_ image: UIImage) -> Self`
    - 

- `func setFocusImageColor(_ color: UIColor) -> Self`
    - 

- `func setFocusImageSize(_ size: CGFloat) -> Self`
    - 


### Step-by-Step Guide


### See also
- [Integrating MCamera](Integration)
- [Customising MCamera Screens](Customizing-MCamera-Screens)