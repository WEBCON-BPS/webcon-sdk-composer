# Troubleshooting

## `Verify plugins` fails after registering the package

**Most likely: version mismatch.** The SDK NuGet (`WEBCON.SDK` from 2027,
`WEBCON.BPS.2026.SDK.Libraries` for 2026) or the WEBCON Visual Studio extension doesn't match
your environment.

- `master` → use the **newest** SDK libraries + extension.
- `bps-on-demand` → use the **release of your specific instance**. From 2027 the oldest release
  you support is the safe pick: the API is append-only, so the plugin keeps loading on newer hosts.
- A 2026 plugin does not load on 2027 when it uses an API 2027 removed — rebuild it against
  `WEBCON.SDK` (see [sdk-reference](sdk-reference/README.md#targeting-webcon-2026)).

Fix the version in
[`templates/dotnet-plugin/Webcon.Addon.Template.csproj`](../templates/dotnet-plugin/Webcon.Addon.Template.csproj),
restore, Publish again, and re-register.

## The project won't build / SDK types not found

- Restore NuGet packages (the SDK comes from NuGet — search phrase `webcon`).
- Confirm the target framework: **`net10.0`** for WEBCON 2027, **`netstandard2.0`** for 2026
  (a `net9.0` build won't load in the 2026 Service on .NET Framework 4.7.2).
- Confirm the SDK PackageReference is present: `WEBCON.SDK` (2027) or
  `WEBCON.BPS.2026.SDK.Libraries` (2026).

## No "Publish" / SDK Tools window in Visual Studio

The WEBCON extension for Visual Studio isn't installed (it provides SDK Tools). Install it
from the VS Marketplace and match its version to your environment. `tools/Build-Addon.ps1`
packages without it.

## A library loads locally but fails at runtime in WEBCON

The library is not shipped, or (WEBCON 2026) shipped for the wrong runtime. List it in the
manifest `dependencies`; in 2026 a Custom Action runs in the **Service (.NET Framework 4.7.2)**,
so split runtime-specific builds into service/portal dependencies. See
[dependencies](dependencies.md).

## The package upload is rejected

A consent of level `sensitive` or `privileged` has no `reason`, or a consent id differs from a
known one only in letter case. `Build-Addon.ps1` catches the first before building. See
[packaging.md](packaging.md#whats-inside-the-zip).

## Registration is blocked / plugin won't run

The environment needs a valid **WEBCON SDK license** to register and run plugins. Verify your
environment is licensed for SDK.

## Strong-name / signing errors when distributing

`temporary_key.snk` is for local work only. For distribution, generate and use **your own**
strong-name key (`AssemblyOriginatorKeyFile` in the `.csproj`).

## A `tools/` script fails with "The string is missing the terminator"

You are on a checkout from before the scripts were made ASCII-only, running Windows
PowerShell 5.1: it reads a UTF-8 file without a byte-order mark as the system code page, so a
`—` in the file breaks parsing. Pull the latest version. The scripts run in both Windows
PowerShell 5.1 and PowerShell 7; `tests/Workspace.Tests.ps1` checks that they stay ASCII.

Just installed PowerShell 7 with `winget install Microsoft.PowerShell` and `pwsh` is "not
recognised"? Already-open terminals and apps do not see the new `PATH` yet. Restart them, or
call `%LOCALAPPDATA%\Microsoft\WindowsApps\pwsh.exe` directly.

## An SDK type is "index-only" or a generated block hides an overload

`docs/sdk-reference/` shows one overload per name and parameter count, and only signatures for
"in-depth" types. For anything else, read the assembly itself:

```powershell
./tools/sdk-reference/Inspect-SdkType.ps1 AutomationParam            # every overload, ctors with defaults
./tools/sdk-reference/Inspect-SdkType.ps1 AutomationParamValue -IL   # what the methods actually call
```

It reads `WebCon.WorkFlow.SDK.dll` from your NuGet cache as metadata only, so no decompiler is
needed. Calls into WEBCON host assemblies show up by name only, because their code is not in the
package. A type you need often belongs in `Generate-SdkReference.ps1`'s in-depth list.
