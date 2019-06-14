# How to Use The Library in an Existing Solution

To use this library, you must have an existing C/C++ solution which [targets a x64 bit platform!](https://docs.microsoft.com/en-us/cpp/build/how-to-configure-visual-cpp-projects-to-target-64-bit-platforms?view=vs-2019) The target Windows 10 platform version is 10.0.17763.0 To set or change in your project, follow the instructions available here --> [How to: Use the Windows 10 SDK in a Windows Desktop Application](https://docs.microsoft.com/en-us/cpp/windows/how-to-use-the-windows-10-sdk-in-a-windows-desktop-application?view=vs-2019)

1. Download the repository as a zip or clone it
2. Extract the zip to a folder
3. **Open the ImageInLib solution file in the extracted folder and build it first!**. To find it see [solution file location](https://github.com/ImageInLib/ImageInLib/tree/master/ImageInLib)
4. Add the ImageInLib.lib static library file. This .lib file can be found in ImageInLib -> x64 -> Debug/Release folder. You have to follow step 3 to find this folders and files! Read more about this at [Consuming static libraries](https://docs.microsoft.com/en-us/cpp/build/adding-references-in-visual-cpp-projects?view=vs-2019).
5. In your existing solution's project, go to Project Properties > Configuration Properties > C/C++ > General and modify the **Additional Include Directories** property to include the following directories from the extracted folder: [...\src](https://github.com/ImageInLib/ImageInLib/tree/master/ImageInLib/ImageInLib/src), [...\include](https://github.com/ImageInLib/ImageInLib/tree/master/ImageInLib/ImageInLib/include)
8. The next step is adding the vtk static library files. This step is similar to step 4. The lib files are located in ..\external_libs\vtk\lib64.  Read from [here](https://stackoverflow.com/a/4446085) or see this [example](https://support.pixelink.com/support/solutions/articles/3000044961-configuring-visual-studio-for-c-c-projects) to add to the existing project. For the **Linker -> Input -> Additional Dependencies** add the following lib files:

* vtkalglib-8.1d.lib
* vtkCommonCore-8.1d.lib
* vtkIOLegacy-8.1d.lib
* vtksys-8.1d.lib
* vtkCommonDataModel-8.1d.lib
* vtkCommonSystem-8.1d.lib
* vtkCommonMath-8.1d.lib
* vtkCommonMisc-8.1d.lib
* vtkCommonExecutionModel-8.1d.lib
* vtkCommonTransforms-8.1d.lib
* vtkIOCore-8.1d.lib

9. Final step is to build the whole solution and start using the library in your solutions as shown our [Wikis](https://github.com/ImageInLib/ImageInLib/wiki)

In case of any issues please let us know in our [Issues Page](https://github.com/ImageInLib/ImageInLib/issues). We will be happy to respond to any and also improve.

Happy Coding!

