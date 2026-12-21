# Building the package

What you register in Designer Studio is a **`.zip`**. There are two ways to produce it, and
they make the same thing.

## With the script in this repo

```powershell
./tools/Build-Addon.ps1 -Path addons/VatLookup
```

- **.NET add-on** — `dotnet build -c Release`, then zips `<Assembly>.dll` + `<Assembly>.json`,
  plus every library named in the manifest, plus a UI control's `.bpspkg` if one sits in `bin\`,
  plus (WEBCON 2027) `bom.json` and the package icon. It stops before the build when a consent
  that needs a `reason` has none — WEBCON would reject the upload.
- **JS custom control** — `npm ci`, `npx gulp` (produces the `.bpspkg`), `npx publish-sdk`
  (wraps it with the plugin manifest).

Result: `addons/<Name>/publish/<Name>.zip`.

It mirrors what SDK Tools does, including the parts that are easy to get wrong by hand: the
build output is probed by the csproj's `TargetFramework`, and for a WEBCON 2026 manifest the
`version` is re-derived from the SDK NuGet major version and runtime-specific libraries land in
their own folders. One deliberate difference: SDK Tools increments `AssemblyVersion` on every
Publish, while here you pass `-Version`, so rebuilding the same commit gives the same package.

Pass `-Version 1.2.3.4` to stamp `AssemblyVersion` before building. Designer Studio identifies
and upgrades packages **by that version**, so give every package you hand out a fresh one.
Leave it off and the version in `Properties/AssemblyInfo.cs` is used as-is, which is what you
want while iterating locally.

## In Visual Studio (SDK Tools)

With the WEBCON extension for Visual Studio installed: **View → Other Windows → WEBCON SDK
Tools → Publish**. It bumps `AssemblyVersion`, builds the startup project, and writes the
package to `/Publish`. Convenient if you already work in Visual Studio; the script above is
there so you do not have to.

One .NET add-on = one solution: SDK Tools publishes a single solution with one startup
project. `New-Addon.ps1` gives each add-on its own `.sln`.

## What's inside the zip

| Entry | Always? |
|---|---|
| `<Assembly>.json` — the manifest | yes |
| `<Assembly>.dll` | .NET add-ons |
| `<Name>.bpspkg` — the front-end bundle | JS custom controls, and .NET plugins that ship a UI |
| extra libraries in the root | when the manifest's `dependencies` names them |
| `bom.json` — the libraries in the package, CycloneDX | WEBCON 2027; the SDK package writes it on every build |
| the package icon | WEBCON 2027, when `package.icon` names one |
| `serviceDependencies/` and `portalDependencies/` | WEBCON 2026 only — see [dependencies.md](dependencies.md) |

The WEBCON 2027 manifest (`$schema` lets the editor check it):

```json
{
  "$schema": "https://developer.webcon.com/schemas/package-manifest/v1/package-manifest.schema.json",
  "package": { "guid": "3f2c9a1e-7b4d-4e8a-9c61-0d5e2f8b7a43", "name": "VAT lookup", "version": "1.0.0" },
  "extensions": [
    {
      "guid": "8dc0b415-58f4-44ec-a84d-1e0a6ba7dfde",
      "name": "VAT lookup",
      "description": "Fills company data from the EU VIES service by VAT number.",
      "assembly": "Webcon.Addon.VatLookup",
      "class": "Webcon.Addon.VatLookup.Plugin.VatLookupAction",
      "type": "CustomAction",
      "consents": {
        "documents:write": {},
        "network:outbound": { "reason": "Queries the EU VIES service for the VAT number on the form." }
      }
    }
  ],
  "dependencies": []
}
```

- **`guid` must be stable per plugin** — it is the identity WEBCON upgrades against. Never reuse
  one from another add-on, and never regenerate it for an existing plugin. `package.guid` is the
  same for the whole product across its versions; `package.version` is SemVer.
- **`type`** is the base class name without its generic arity: `CustomAction`,
  `CustomBusinessRule`, `CustomDataSource`, `FormFieldExtension`, `CustomLabelPrint`,
  `CustomRESTAuthentication`, `CustomDatabaseAuthentication`.
- **`consents`** say what the plugin needs. `dotnet build -t:WebconConsents` fills them from the
  code; a `sensitive` or `privileged` consent needs a `reason` for the administrator. Optional in
  2027.1, mandatory later.
- **`availableActions`** (actions only) narrows where the action can run: `TimeOut`,
  `MenuButton`, `OnOpen`, `Recurrent`, `OnDelete`, `OnSave`, `Transition`. Absent means everywhere.
  It replaces `CustomAction.AvailableActionTriggers`.
- `name`, `description` and `reason` take a plain string or `{ "default": …, "translations": { "pl": … } }`.
- Several plugins can share one package — add an entry each.

A **WEBCON 2026** manifest has no `package`, `consents` or `availableActions`, capitalises the
plugin keys (`Guid`, `Name`, …) and ends with `"serviceDependenciesPaths": []` and
`"version": "26"`. `New-Addon.ps1` writes that form when `webconVersion` is `2026`.

Reference: [developer.webcon.com — package overview](https://developer.webcon.com/docs/package-overview)
and the [2027.1 changes](https://developer.webcon.com/2027/resources/Migration-document_2027.1.pdf).

## Then

[Register it in Designer Studio](deploy-designer-studio.md) and run **Verify plugins**. A
version mismatch between your SDK NuGet and the target environment shows up there, not at
build time — see [troubleshooting.md](troubleshooting.md).
