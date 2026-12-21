**`CustomFilesManager`** — `WebCon.WorkFlow.SDK.Tools.Files`

Class for custom files management.

- `Task<CustomFile> GetFileAsync(Guid guid)` *(method)* — Downloading custom file
- `Task<CustomFile> GetFileWithAdminPrivilegesAsync(Guid guid)` *(method)* — Downloading custom file without checking the current user's permissions
- `String GetUrl(Guid guid, FileViewMode viewMode)` *(method)* — Get url to file
- `Boolean TryRemoveFile(Guid guid)` *(method)* — Removing custom file
- `Task<Guid> UploadFileAsync(CustomFile file)` *(method)* — Uploading new custom file
