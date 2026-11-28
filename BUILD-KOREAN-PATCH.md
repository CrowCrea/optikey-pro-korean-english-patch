# OptiKey Pro 3.2.5 Korean–English typing patch

CrowCrea modified the OptiKey Core keyboard layouts and input handling on 2026-11-29. This unofficial build is based on upstream OptiKey v3.2.5, commit `e1021d034b7fd73dd414b46491db4ae4080d3510`.

The modified OptiKey source is distributed under the GNU General Public License, version 3. See `LICENSE.txt` and retain the notices in the original source. [Upstream release](https://github.com/OptiKey/OptiKey/releases/tag/v3.2.5)

## Build the replacement DLL

Use Windows, Visual Studio MSBuild with C# desktop/WPF support, and .NET Framework 4.6 reference assemblies. Restore the NuGet packages specified by the original solution. With `nuget.exe` on PATH in a Developer Command Prompt, run from this folder:

```bat
nuget restore OptiKey.sln
msbuild src\JuliusSweetland.OptiKey.Core\JuliusSweetland.OptiKey.Core.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU
```

If the .NET Framework 4.6 targeting pack is unavailable on your machine, obtain the 4.6 reference assemblies through the `Microsoft.NETFramework.ReferenceAssemblies.net46` NuGet package and add `/p:FrameworkPathOverride=PATH_TO_NET46_REFERENCE_ASSEMBLIES` to the MSBuild command. The directory must contain `mscorlib.dll`. The version used for the patch build was 1.0.3.

The output is `src/JuliusSweetland.OptiKey.Core/bin/Release/OptiKey.dll`. The optional `MouseSlim.xml` is a separate dynamic keyboard definition and does not need compiling.
