This guide shows you how to use the [Nullable](https://www.nuget.org/packages/Nullable) package with a traditional .NET Framework application which uses the old `.csproj` format by setting up a small demo application. If your project uses the new SDK `.csproj` style you can simply follow the .NET Standard/Core installation path.


## Prerequisites

This guide requires an installation of Visual Studio 2019 which supports Nullable Reference Types. This can easily be done by updating to the latest version and ensuring that the .NET Core 3.0 SDK is installed.


## 1. Create the project

Create a new Console Application targeting the traditional .NET Framework. The target framework version doesn't matter as long as you choose a version >= 2.0.


## 2. Ensure that you can install NuGet Packages via Package References

> :warning: **Important:** <br/>
> At the moment, the Nullable package is **not compatible** with the classig `packages.config` file (see [this issue](https://github.com/manuelroemer/Nullable/issues/1) for an explanation).
> This can easily be circumvented by using [Package References](https://docs.microsoft.com/en-us/nuget/consume-packages/package-references-in-project-files)
> instead of the `packages.config` file though.

To ensure that you can install packages as package references, go to _Visual Studio Options_ > _NuGet Package Manager_ > _General_ and ensure that the _Allow format selection on first package install_ checkbox is checked.
![Package References CheckBox](https://user-images.githubusercontent.com/30902964/65958953-f9255200-e450-11e9-8705-f8cd899bc74e.png)


2. Go into the Visual Studio Options > NuGet Package Manager and select the "Allow format selection on first package install" checkbox. This allows you to choose if you want to use a packages.config file or package references when you install your first package.  
  

3. Go into the package manager by right clicking "References" > "Manage NuGet packages...". Search for "Nullable" and install the package. In the dialog which pops up, choose the "Package reference in project file" option.  
  ![grafik](https://user-images.githubusercontent.com/30902964/65958978-06424100-e451-11e9-80bf-067360480a7f.png)
4. Enable C# 8.0 so that you have Nullable support by unloading and editing your project and then editing the XML like in the third image:
  ![grafik](https://user-images.githubusercontent.com/30902964/65959014-2540d300-e451-11e9-8294-9b7d20f08379.png)  
  ![grafik](https://user-images.githubusercontent.com/30902964/65959023-2d990e00-e451-11e9-974c-c3e4f5b0d5fc.png)  
  ![grafik](https://user-images.githubusercontent.com/30902964/65959041-3e498400-e451-11e9-8fdd-c8c7049dd98f.png)
5. Reload your project - you should now be able to use the attributes in existing code.  
  ![grafik](https://user-images.githubusercontent.com/30902964/65959054-443f6500-e451-11e9-8bbe-656123cc75a6.png)
6. Try it out by, for example, pasting the code below and checking if the warnings are shown:
  ![grafik](https://user-images.githubusercontent.com/30902964/65959122-76e95d80-e451-11e9-92f7-2fd73bf1d855.png)