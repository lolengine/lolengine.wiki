Some important documentation about the internals:
- [MSBuild concepts](https://learn.microsoft.com/en-us/visualstudio/msbuild/msbuild-concepts?view=vs-2022): properties, items, targets, tasks…
- [`.vcxproj` and `.props` file structure](https://learn.microsoft.com/en-us/cpp/build/reference/vcxproj-file-structure?view=msvc-170)
- [How MSBuild builds projects](https://learn.microsoft.com/en-us/visualstudio/msbuild/build-process-overview?view=vs-2022): details about evaluation phase, execution phase, etc.
- [MSBuild internals for C++ projects](https://learn.microsoft.com/en-us/cpp/build/reference/msbuild-visual-cpp-overview?view=msvc-170): details about properties and targets specific to C++ projects
- [Customizing C++ builds](https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-cpp-builds?view=vs-2022)

## Properties

- Empty properties can be declared using `<Foo />` instead of `<Foo></Foo>`
- Property definitions can use C# functions: [Property functions](https://learn.microsoft.com/en-us/visualstudio/msbuild/property-functions?view=vs-2022)

## Minimal .vcxproj file for C++

This is a synthesis of the [Visual Studio 2022 documentation](https://learn.microsoft.com/en-us/cpp/build/reference/vcxproj-file-structure?view=msvc-170), the contents of the Microsoft-provided toolchain, and additional information gathered from experiments.

```xml
<Project DefaultTargets="Build" ToolsVersion="4.0" xmlns='http://schemas.microsoft.com/developer/msbuild/2003'>
```
The root node. Defines the MSBuild version and the targets that are built by default.

```xml
  <ItemGroup Label="ProjectConfigurations" />
```

- This is the useless, ultra verbose, `Debug|Win32` / `Release|x64` / … list of all possible platform/configuration settings.
- Only read by the IDE, not used at build time.
- Can be defined in a separate, shared property sheet, which is preferable because the IDE will not try to modify it.

```xml
  <PropertyGroup Label="Globals" />
```

- Global project settings: `ProjectGuid`, `RootNamespace`, `ApplicationType`…
- Should not be platform- or configuration-dependent.

```xml
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.default.props" />
```

- Shipped with Visual Studio. Should not be modified.
- Makes use of `Platform`, `Configuration`, `ApplicationType`, `ApplicationTypeRevision`… and sets defaults for them if not present:
- Imports `Microsoft.Common.props`
- Imports `Default.props` from the Application Type folder
- Imports `$(ForceImportAfterCppDefaultProps)` at the very end

```xml
  <PropertyGroup Label="Configuration" />
```

- Conditional configuration group for properties that depend on `Configuration`, `Platform` etc.
- Will affect what `Microsoft.Cpp.props` will include or not (for instance `CharacterSet`)

```xml
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.props" />
```

- Default values for tools: compiler options, warning level, optimisations…
- Imports `$(ForceImportBeforeCppProps)` at the very beginning
- Imports `Microsoft.Cpp.ToolsetLocation.props` which itself:
  - Imports `Platform.props` from the selected platform
- Imports `$(ForceImportAfterCppProps)` at the very end

```xml
  <ImportGroup Label="ExtensionSettings" />
```

- For custom builds, this section is for importing `.props` files

```xml
  <ImportGroup Label="PropertySheets" />
```

- User property sheets, usually one group per configuration

```xml
  <PropertyGroup Label="UserMacros" />
```

- Properties used to customize the build process.
- Empty in a Visual Studio project because this is handled by property sheets instead.

```xml
  <PropertyGroup />
```

- Per-configuration properties
- This is the section that the IDE will write into when using the Project Properties dialog
- *Must* have a configuration condition attached
- *Must* come after `Microsoft.Cpp.props`
- *Must* be the first property group that doesn’t have a `Label`

```xml
  <ItemDefinitionGroup />
```

- Per-configuration item definitions; same restrictions as the `PropertyGroup` above

```xml
  <ItemGroup />
```

- The source files for the project

```xml
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.targets" />
```

- Define the C++ targets for build, clean, etc.
- Imports `Microsoft.Cpp.Current.targets` which itself:
  - Imports `$(ForceImportBeforeCppTargets)` at the very beginning
  - Imports `Platform.targets` from the selected platform, which itself:
    - Imports `Microsoft.CppCommon.targets`, which itself:
      - Imports `Microsoft.CppBuild.targets`, which itself:
        - Imports `Microsoft.BuildSteps.Targets`, which itself:
          - Imports `Microsoft.Common.targets`, which itself:
            - Imports `Microsoft.Common.CurrentVersion.targets`, which itself:
              - Imports `$(MSBuildProjectFullPath).user`
  - Imports `Microsoft.CppClean.targets`
  - Imports `$(ForceImportAfterCppTargets)` at the very end
- Imports `Microsoft.Cpp.DesignTime.targets` when in the IDE

```xml
  <ImportGroup Label="ExtensionTargets" />
```

- For custom builds, this section is for importing `.targets` files

```xml
</Project>
```
