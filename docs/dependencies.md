# Package dependencies & runtimes

The most common SDK integration error is a library that is not shipped, or is shipped for the
wrong runtime. This page explains the rule.

## WEBCON 2027: one runtime

| Component | Runtime |
|---|---|
| **WEBCON Service** (workflow engine, where actions run) | **.NET 10** |
| **WEBCON Portal** (web) | **.NET 10** |

Every plugin runs on .NET 10 — including data sources used by the company structure and
HotFolders, which ran on .NET Framework in 2026. The template targets **`net10.0`**.

Every library the plugin needs goes in the manifest **`dependencies`** node, built for .NET 10 or
.NET Standard 2.0. `serviceDependenciesPaths` and `portalDependenciesPaths` are no longer
supported — remove them.

## WEBCON 2026: two runtimes

| Component | Runtime |
|---|---|
| **WEBCON Service** | **.NET Framework 4.7.2** |
| **WEBCON Portal** | **.NET 9** |

A 2026 add-on (`webconVersion: 2026`) targets **`netstandard2.0`** so the one DLL loads in
**both** runtimes; a `net9.0` build would not load in the Service. A plugin that runs *only* in
the Portal MAY target `net9.0` — the spec records the choice and why.

| Your library targets… | Put it in… | Why |
|---|---|---|
| `.NET Standard 2.0` | `dependencies` | Loads in both runtimes. |
| code that runs in the **Service** | `serviceDependenciesPaths` | Must match 4.7.2. |
| code that runs in the **Portal** | `portalDependenciesPaths` | Must match .NET 9. |

A Custom Action runs in the **Service**.

## Libraries the host already has

The SDK package (`runtime` excluded) and its own dependencies — `Microsoft.Data.SqlClient`, and in
2027 `System.Security.Cryptography.Pkcs` — come from the WEBCON host. Do not list them in
`dependencies`.

## The sample

The Hello World sample uses only the SDK itself and adds **no** extra dependencies — so its
manifest `dependencies` is empty and it registers cleanly.

See also: [packaging.md](packaging.md).
