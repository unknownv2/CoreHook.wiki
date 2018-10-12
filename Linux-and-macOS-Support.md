.NET Core runs on [Linux](https://docs.microsoft.com/en-us/dotnet/core/linux-prerequisites?tabs=netcore2x) and [macOS](https://docs.microsoft.com/en-us/dotnet/core/macos-prerequisites?tabs=netcore2x) operating systems so in the future, the plan is to add full support for those as well. Currently, there is a lot more research and coding I would like to take my time with so for now, only Windows is officially supported.

You can track the development progress for those systems by looking at the [develop-unix branch of CoreHook](https://github.com/unknownv2/CoreHook/tree/develop-unix). 

These repositories will also be used to develop for those systems:

* [CoreHook.ProcessInjection](https://github.com/unknownv2/CoreHook.ProcessInjection)
* [Unix branch of CoreHook.Host](https://github.com/unknownv2/CoreHook.Host/tree/unix)

### Current Progress
Linux support *works* using the [LinuxDetours](https://github.com/unknownv2/LinuxDetours) library as a base and renaming it from `libdetours` to `libcorehook32` or `libcorehook64` depending on your target architecture. But the code is very fragile and I feel that a lot more work needs to be done to make it reliable and usable.