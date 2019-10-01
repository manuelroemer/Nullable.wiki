This guide shows you how to use the [Nullable](https://www.nuget.org/packages/Nullable) package
with a project using the new SDK style `.csproj` format.


## Prerequisites

This guide requires an installation of Visual Studio 2019 which supports Nullable Reference Types.
This can easily be done by updating to the latest version and ensuring that the .NET Core 3.0 SDK is installed.


## 1. Create the project

Create a new .NET Core console application (the .NET Core version doesn't matter). <br/>
For the sake of learning something, the project will target .NET Core 3.0 and the traditional
.NET 4.7, i.e. it will multi-target different runtimes.

Double click the `{YourProject}.csproj` file and replace it with the following code:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFrameworks>netcoreapp3.0;net47</TargetFrameworks>
    <LangVersion>8.0</LangVersion>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

This multi-targets your project and enables C# 8.0 with Nullable Reference Type support.


## 2. Install the package

As a next step, you can install the [Nullable](https://www.nuget.org/packages/nullable) package.
This can, for example, be done by opening the NuGet package manager by right clicking
_References_ > _Manage NuGet packages..._, searching for _"Nullable"_ and then installing the
package that appears.

Alternatively, run one of the following commands:

```sh
Install-Package Nullable

--or--

dotnet add package Nullable
```


## 3. Try out the attributes

Congratulations - you have done it! You should now be able to use the Nullable Attributes in the
project. Go ahead and try it out by replacing `Program.cs` with this code:

```csharp
namespace NullableDemo
{
    using System;
    using System.Diagnostics.CodeAnalysis;

    public class Program
    {
        [AllowNull]
        public static string AllowsNull { get; set; } = "Hello";
        public static string DoesntAllowNull { get; set; } = "Hello";

        public static void Main()
        {
            AllowsNull = null;
            DoesntAllowNull = null; // Should warn.
        }
    }
}
```

If you have done everything correctly, you can now build your project and use these attributes.
Furthermore, the code above should produce a compiler warning at the line with the comment.


If you are interested, you can verify that the `NullableAttributes.cs` file only gets added
to the .NET 4.7 build target (after all, .NET Core 3.0 already provides the attributes in the BCL).
To do this, ensure that Visual Studio is in the .NET 4.7 context by selecting the value in the 
box highlighted with an arrow in the image below.

![.NET 4.7 Context](assets/guide-netcore/Switch-Fw-Net47.png)

Afterwards, put your cursor on `[AllowNull]` in the code and press `F12`. The `NullableAttributes.cs` 
file should now be opened and you can see the code that will be compiled together with your project.

If you switch the combo box to .NET Core 3.0, the behavior will change. Instead of opening the
`NullableAttributes.cs` file, Visual Studio will open .NET Core's definition of these attributes.
This happens, because the file no longer gets added to your build!