# WEBCON SDK 2026 — signatures

> **SDK**: WEBCON.BPS.2026.SDK.Libraries `26.1.6.209` · **Source**: `WebCon.WorkFlow.SDK.xml` + `.dll` (metadata)
> **Regenerate**: `.\tools\sdk-reference\Generate-SdkReference.ps1 -SdkVersion 26.1.6.209 -OutputDir docs\sdk-reference-2026`

For add-ons with `webconVersion: 2026`. Many environments still run 2026, and its API differs from
2027: instance ids are `Int32`, `GetDocumentByIdAsync` takes `skipPermissionsCheck`,
`ConfigEditableDropDownList` and `Tools.Log.Logger` still exist, `CustomAction.AvailableActionTriggers`
narrows where an action runs.

This folder is fully generated — **do not hand-edit it**:

| File | |
|---|---|
| [index-by-namespace.md](index-by-namespace.md) | every public 2026 type, with enum values. `in-depth → <page>` names a page of the [2027 reference](../sdk-reference/README.md); the 2026 signatures of that type are in `.generated/`. |
| [`.generated/`](.generated/) | one signature block per in-depth type, `<Namespace>_<Type>.md`, e.g. `Documents_DocumentsManager.md`. |

How to read it:

1. Find the type in [index-by-namespace.md](index-by-namespace.md).
2. Take its **signatures** from `.generated/` here — never from the 2027 pages.
3. Take the **explanations** (what a base class is for, how a config attribute renders, field
   mapping, automation parameters) from the matching page of the [2027 reference](../sdk-reference/README.md),
   and check every name it uses against step 2. The 2027 pages say where 2026 differs.
4. Anything not covered: `.\tools\sdk-reference\Inspect-SdkType.ps1 -SdkVersion 26.1.6.209 -Type <name>`.

The full list of what 2027 removed or changed is WEBCON's
[Changes to SDK & API 2027.1](https://developer.webcon.com/2027/resources/Migration-document_2027.1.pdf).
