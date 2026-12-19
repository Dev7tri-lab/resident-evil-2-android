# AC3 DXVK 1.7.2 Android Port Attempt

## Confirmed

- The supplied archive is upstream DXVK 1.7.2 and contains no Android/native WSI layer.
- The isolated port used DXVK-native 1.9.2b as its Android integration scaffold and included the compact diagnostic exporter in the app source.
- The final permitted APK build configured the Android target and began C++ compilation, but stopped at 8 of 224 compilation steps. No APK was produced.

## Ruled out

- This build did not reach device testing, so it establishes nothing about whether DXVK 1.7.2 changes the black frame.
- The compile failure is a native-port compatibility problem, not evidence for or against the Vulkan rendering hypothesis.
- The earlier barrier-enabled capture left the selected draw's target all zero before and after the draw. Those three barriers together did not fix that captured output; this does not rule out every synchronization issue.

## Tried

- Prepared an isolated 1.7.2 source tree with Android surface creation, runtime Vulkan-loader routing, feature negotiation/logging, and the three `AC_VK_*` barrier switches.
- Adjusted shader generation for the 1.7.2 source layout; 52 built-in shaders validated for Vulkan 1.1.
- Ran one final APK build attempt. It failed on legacy Win32 thread APIs/types (`CreateThread`, `GetCurrentThreadId`, `HINSTANCE`, `DEVMODEW`, among others) and a `D3D11_COPY_FLAGS` header conflict.

The DXVK-version-specific source delta is captured in [AC3_DXVK172_ANDROID_PORT.patch](./AC3_DXVK172_ANDROID_PORT.patch). It applies to the prepared AC3 diagnostic source tree with `git apply --unidiff-zero`; it is not a standalone port and does not include the supplied game/source archives. No further build was run, and the port remains unverified.
