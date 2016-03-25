# Building the Sharing library
On Windows, just run HoloToolkit\Sharing\BuildAll.bat.  This will run all the other scripts necessary to build the library from scratch:  
* **BuildDependencies.bat** Builds all of the open source 3rd party libraries that the Sharing library uses.  These are located in HoloToolkit\Sharing\Src\External
* **BuildSharingLib.bat** Builds the Sharing library itself.  It does using the library's Visual Studio solution in HoloToolkit\Sharing\Src\Solutions\VisualStudio
* **CopyToSDK.bat** Copies the built binaries, wrapper APIs, headers, and tools ready to be used in your projects to HoloToolkit\Sharing\SDK

# Running the Server
The Sharing session server is a 64-bit Win32 application that can be run at a command prompt or as a Windows service.  App using the HoloToolkit.Sharing client can connect to this service to discover each other, join into sharing sessions together, and facilitates VoIP communications and Holographic anchor sharing.  

After running BuildAll.bat, the Sharing Service can be found at HoloToolkit\Sharing\SDK\Server\SharingService.exe.  

To run the server from the command prompt, run:
> SharingService.exe -local

To install as a service on the local machine open an administrator command prompt and run:
> SharingService.exe -install

To uninstall as a service on the local machine open an administrator command prompt and run:
> SharingService.exe -remove
