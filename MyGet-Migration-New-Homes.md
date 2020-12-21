# New homes

A mapping of old feeds to new homes. Not all feeds were in use, so not all feeds have a new home. Some active feeds split into multiple feeds. Any feed making up the "dotnet product" or tools supporting the build will now be publishing to the [standard Arcade feeds](https://github.com/dotnet/arcade/blob/f823657f736682a70ea43df9a949fe25391583b6/Documentation/CorePackages/Publishing.md#which-feeds-does-arcade-infra-publish-to). 

Existing packages from dotnet.myget.org are archived in the Azure Artifacts [myget-legacy] feed. Except for the dotnet-core feed, which is archived in a Sleet static feed at [blob/dotnet-core].

Feel free to contact .NET Core Engineering via [any of the usual methods](How-to-get-a-hold-of-Engineering-Servicing) for support.

| dotnet.myget.org feed      | new location                     |
| -------------------------- | -------------------------------- |
| [aspnet-signalr]           | [myget-legacy]                   |
| [aspnetcore-dev]           | [dotnet5]                        |
| cli-deps                   | None                             |
| [dotnet-buildtools]        | [myget-legacy]                   |
| [dotnet-core]              | [blob/dotnet-core]               |
| [dotnet-coreclr]           | None                             |
| [dotnet-corefxlab]         | [dotnet-experimental]            |
| dotnet-corefxtestdata      | [dotnet5-transport]              |
| dotnet-interactive         | [dotnet-tools]                   |
| dotnet-try                 | [dotnet-tools]                   |
| experimental-vs-packages   | [dotnet5], [vssdk], [vs-impl]    |
| [format]                   | [dotnet-tools]                   |
| [fsharp]                   | [dotnet-tools]                   |
| katana                     | None                             |
| [katana-dev]               | None                             |
| msbuild                    | [dotnet5], [dotnet-tools]        |
| mstestv2                   | [test-tools]                     |
| [nuget-beta]               | [nuget-build]                    |
| [nuget-build]              | [nuget-build]                    |
| [nuget-volatile]           | [nuget-build]                    |
| [open-xml-sdk]             | None                             |
| [orleans-ci]               | [orleans-builds]                 |
| [roslyn]                   | [dotnet5], [vssdk], [vs-impl]    |
| [roslyn-analyzers]         | [dotnet5], [vssdk], [vs-impl]    |
| roslyn_concord             | [dotnet5], [vssdk], [vs-impl]    |
| roslyn-master-nightly      | [dotnet5], [dotnet-tools]        |
| [roslyn-tools]             | [dotnet5], [vssdk], [vs-impl]    |
| [sourcelink]               | [dotnet-tools]                   |
| [symstore]                 | [dotnet-tools]                   |
| system-commandline         | [dotnet5]                        |
| [uwpcommunitytoolkit]      | [WindowsCommunityToolkit-WinUI3] |
| vstest                     | [test-tools]                     |
| vsunittesting              | [dotnet-tools]                   |

[blob/dotnet-core]: https://dotnetmygetlegacy.blob.core.windows.net/dotnet-core/index.json
[dotnet-experimental]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=dotnet-experimental
[dotnet-tools]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=dotnet-tools
[dotnet5]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=dotnet5
[dotnet5-transport]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=dotnet5-transport
[myget-legacy]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=myget-legacy
[nuget-build]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=nuget-build
[orleans-builds]: https://dev.azure.com/orleans/orleans-public/_packaging?_a=feed&feed=orleans-builds
[test-tools]: https://dev.azure.com/dnceng/public/_packaging?_a=feed&feed=test-tools
[vs-impl]: https://dev.azure.com/azure-public/vside/_packaging?_a=feed&feed=vs-impl
[vssdk]: https://dev.azure.com/azure-public/vside/_packaging?_a=feed&feed=vssdk
[WindowsCommunityToolkit-WinUI3]: https://dev.azure.com/dotnet/WindowsCommunityToolkit/_packaging?_a=feed&feed=WindowsCommunityToolkit-WinUI3

[aspnet-signalr]: https://dotnet.myget.org/gallery/aspnet-signalr
[aspnetcore-dev]: https://dotnet.myget.org/gallery/aspnetcore-dev
[dotnet-buildtools]: https://dotnet.myget.org/gallery/dotnet-buildtools
[dotnet-coreclr]: https://dotnet.myget.org/gallery/dotnet-coreclr
[nuget-beta]: https://dotnet.myget.org/gallery/nuget-beta
[nuget-build]: https://dotnet.myget.org/gallery/nuget-build
[nuget-volatile]: https://dotnet.myget.org/gallery/nuget-volatile
[roslyn-tools]: https://dotnet.myget.org/gallery/roslyn-tools
[fsharp]: https://dotnet.myget.org/gallery/fsharp
[fsharp-preview]: https://dotnet.myget.org/gallery/fsharp-preview
[uwpcommunitytoolkit]: https://dotnet.myget.org/gallery/uwpcommunitytoolkit
[dotnet-corefxlab]: https://dotnet.myget.org/gallery/dotnet-corefxlab
[katana-dev]: https://dotnet.myget.org/gallery/katana-dev
[open-xml-sdk]: https://dotnet.myget.org/gallery/open-xml-sdk
[roslyn]: https://dotnet.myget.org/gallery/roslyn
[roslyn-analyzers]: https://dotnet.myget.org/gallery/roslyn-analyzers
[roslyn-sdk]: https://dotnet.myget.org/gallery/roslyn-sdk
[dotnet-core]: https://dotnet.myget.org/gallery/dotnet-core
[format]: https://dotnet.myget.org/gallery/format
[orleans-ci]: https://dotnet.myget.org/gallery/orleans-ci
[sourcelink]: https://dotnet.myget.org/gallery/sourcelink
[symstore]: https://dotnet.myget.org/gallery/symstore