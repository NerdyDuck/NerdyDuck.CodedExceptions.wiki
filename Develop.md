### NerdyDuck.CodedExceptions Wiki
# Modifying the project

This document explains the solution structure and explains the necessary software and preliminary steps to compile the project successfully.

In this document:
- [Software Prerequisites](#Software)
- [Projects](#Projects)
- [Adding localized resources](#Localization)

### <a href="#Software"></a>Software Prerequisites
- Visual Studio 2015 Update 3 or newer; Any edition will do.
- To compile the *CodedExceptionsDoc* project: [Sandcastle help file builder](https://shfb.codeplex.com/)
- To sign the project output assemblies: Windows&reg; 10 SDK. Optional part of Visual Studio installation, make sure you have it installed.
- Optional: to keep the project's default editor settings (indents, line endings, etc.): [EditorConfig extension](https://visualstudiogallery.msdn.microsoft.com/c8bccfe2-650c-4b42-bc5c-845e21f963)

### <a href="#Projects"></a>Projects
#### CodedExceptionsDesktop, CodedExceptionsUniversal and CodedExceptionsCore
*CodedExceptionsDesktop*, *CodedExceptionsUniversal* and *CodedExceptionsCore* create the desktop, UWP and .NET Core library versions of *NerdyDuck.CodedExceptions*. Most code files are located in the *CodedExceptionsCore* project, and linked into the *CodedExceptionsDesktop* and *CodedExceptionsUniversal* projects. An exception are most classes in the *NerdyDuck.CodedExceptions.Configuration* namespace, as these are very platform specific. All other platform specific differences used in all projects are included or excluded using conditional compilation symbols. The *CodedExceptionsDesktop* project sets the `WINDOWS_DESKTOP` symbol during compilation, the *CodedExceptionsUniversal* project the `WINDOWS_UWP`, and *CodedExceptionsCore* the `NETCORE` symbol.

### <a href="#Localization"></a>Adding localized resources
Currently, the *NerdyDuck.ParameterValidation* library is only localized in English (en-US, the default assembly language), and German (de-DE). If you should happen to do a translation into another language, it would be great to send me a pull request with the translated resource, or contact me by any means, so I can integrate the new language.

Adding a new localized resource to the project is a bit tricky, because, at the moment, Visual Studio does not provide a simple way to share text resources between desktop/core and UWP projects. Desktop and core projects can only use .resx files, while UWP projects only understand .resw files. The funny thing is, both files use the same XML structure to store string resources. In addition, .resx may also contain binary resources (like images or icons).

So, this project uses .resx files (as they are used in two of the three the platforms) to store string resources. For the dekstop and core project (*CodedExceptionsDesktop*, *CodedExceptionsCore*), localization is done using the standard pattern for localizing those project types, by adding the language code to the resource file name,  except for the default language:

![Desktop localization structure](Desktop_Localization1.png "Desktop localization structure")

The UWP project only has links to the .resx files, along with a special link path that simulates the structure that the .resw files require in a UWP project for localization to work.

![UWP localization structure](UWP_Localization1.png "UWP localization structure")

If you want to add a new language, add a new resource file to the *Properties* folder in the *CodedExceptionsCore* project, or create a copy of an existing file, with the appropriate language code in the file name. Translate the resources, then create a simple link to the file in the *Properties* folder of the *CodedExceptionsDesktop* project.

Adding the new language to the UWP project is a bit trickier. Open the *CodedExceptionUniversal.csproj* project file in the editor. If you have the [Productivity Power Tools](https://visualstudiogallery.msdn.microsoft.com/34ebc6a2-2777-421d-8914-e29c1dfa7f5d) extension installed, just right click the project in the Visual Studio solution explorer and select 'Power Commands -> Edit project file' to open the project file in the editor. Otherwise, unload the project first, and then right click the project to edit the project file.

In the project file, find an `ItemGroup` node containing elements named `ResXFiles`:

```XML
  <ItemGroup>
    <ResXFiles Include="..\CodedExceptionsCore\Properties\Resources.resx">
      <Link>Strings\en-US\Resources.resw</Link>
    </ResXFiles>
    <ResXFiles Include="..\CodedExceptionsCore\Properties\Resources.de-DE.resx">
      <Link>Strings\de-DE\Resources.resw</Link>
    </ResXFiles>
  </ItemGroup>

```

Add a new `ResXFiles` node to the `ItemGroup` for a new language. The easiest way is to copy and paste the entry for the German language and replace the language code name (de-DE) with the code name for your new language, both in the `Include` attribute, and the `Link` element. Save the project file, reload and recompile the project, so the new language is added to the *NerdyDuck.CodedExceptions.pri* localization file.

The resources are accessed using the `Properties.Resources` class, which is created by the *Resources.designer.tt* T4 template file. The template reads all entries from the Resources.resx file (en-US version), and creates properties for the entries, along with the scaffolding to access the resource file, for both the desktop/core and universal project. The template is evaluated every time any of the projects are compiled.